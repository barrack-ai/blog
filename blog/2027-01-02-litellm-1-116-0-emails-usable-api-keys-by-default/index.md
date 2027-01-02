---
title: "LiteLLM 1.116.0 Now Emails Usable API Keys by Default, and Only \"false\" Turns It Off"
description: "LiteLLM 1.116.0, released 29 December 2026, puts the working virtual key in key-created emails sent through alerting: [\"email\"]. We ran 1.115.1 and 1.116.0 against a local SMTP sink: the old email held a SHA-256 hash, the new one holds the key, and 0, no or off do not disable it."
slug: litellm-1-116-0-emails-usable-api-keys-by-default
date: 2027-01-02
authors: [dhaya]
tags: [litellm, api-keys, ai-security, security, open-source, llm, ai-infrastructure]
image: ./litellm-1-116-0-emails-usable-api-keys-by-default-cover.png
---

On 29 December 2026, BerriAI released LiteLLM 1.116.0, the open source LLM gateway and proxy that many teams put in front of OpenAI, Anthropic, Bedrock, Vertex and self-hosted models. The wheel reached PyPI at 23:56 UTC that day. Its release notes list 31 breaking changes. One of them changes what a key-created email contains: when a proxy uses `alerting: ["email"]`, the email sent to a key's owner now includes the usable virtual key, not a hash of it. The notes tell operators who do not want that to set `EMAIL_INCLUDE_API_KEY=false` before upgrading.

We downloaded the 1.115.1 and 1.116.0 wheels from PyPI, read the code paths, and ran LiteLLM's own key-created email function in both versions against a local SMTP server. The result confirms the change, and it adds two details the release notes do not spell out. First, the opt-out accepts only the word `false` (in any letter case): `0`, `no` and `off` leave the key in the email. Second, the separate enterprise email integration in the `litellm-enterprise` package already defaulted to including the key before this release. Version 1.116.0 brings the open source email path in line with it.

This post covers what changed, exactly what we tested, what we did not test, and what to check before upgrading.

<!--truncate-->

## What changed in 1.116.0

LiteLLM can send an email when an admin creates a virtual key for a user. There are two code paths for this.

The first is the open source path, enabled with `alerting: ["email"]` in the proxy config and an SMTP server set through `SMTP_HOST`, `SMTP_SENDER_EMAIL` and related variables. The email is built in `litellm/integrations/SlackAlerting/slack_alerting.py`, in the function `send_key_created_or_user_invited_email`.

The second is the enterprise path, in the `litellm-enterprise` package, used when an email logger callback (SMTP, Resend or SendGrid) is configured. The key management hook tries the enterprise path first and falls back to the open source path when the enterprise package is not installed or no enterprise email logger is initialized.

In 1.115.1, the open source path filled the email's key field from the key creation response's `token` field. In the key generation helper, that field is explicitly reassigned to the stored hash of the key just before the email hook runs. A code comment on that line says it remaps the token to the hash and leaves the key in the `key` field. So the 1.115.1 email carried a 64-character SHA-256 hex string.

Pull request [#58887](https://github.com/BerriAI/litellm/pull/58887), merged on 16 December 2026, changed this. Its title describes letting admins email a new, usable key to its owner from the Create Key screen. The PR says the old email "printed the key's hash, which the proxy rejects", and its QA notes report a 401 from `GET /v1/models` when that hash was used as a key. The PR passes the real key into the email function and adds a helper that reads `EMAIL_INCLUDE_API_KEY`:

```python
def _key_shown_in_email(key: str) -> str:
    if get_secret_bool("EMAIL_INCLUDE_API_KEY", default_value=True) is False:
        return "[Key hidden for security - retrieve from dashboard]"
    return key
```

The default is `True`. Unless the variable is set to a value that parses as false, the email contains the key.

The same PR adds a switch to the Create Key screen in the admin UI for emailing the key to its owner. The switch sends `send_invite_email: true` to `POST /key/generate`. The PR's own caveats section notes that the new default also applies to API clients that were already sending `send_invite_email: true`.

## The release notes entry

The 1.116.0 release notes, dated 29 December 2026, list the change among the breaking changes. They say key-created emails under `alerting: ["email"]` now include the usable key, and name three triggers: the admin UI email switch, `send_invite_email: true` on key creation, and bulk key creation. Their instruction is short: "Set `EMAIL_INCLUDE_API_KEY=false` prior to your upgrade."

We confirmed the bulk path in the 1.116.0 source. The `/team/key/bulk_generate` handler calls the same `send_key_created_email` hook for each member key when `send_invite_email` is set. That hook passes `virtual_key=response.key` down through `_send_key_created_email` to the email function.

## What we tested

All tests ran on 2 January 2027 in an isolated Linux container with Python 3.13. We installed `litellm[proxy]==1.115.1` and `litellm[proxy]==1.116.0` from PyPI into separate virtual environments. The proxy extra pulled in `litellm-enterprise` 0.1.96 and 0.1.97 respectively.

We started a local SMTP sink (Python `aiosmtpd`) on `127.0.0.1` that writes every received message to disk. A harness script then:

1. Set `SMTP_HOST`, `SMTP_PORT`, `SMTP_SENDER_EMAIL` and `SMTP_TLS=False` so LiteLLM's real `send_email` function would deliver to the sink.
2. Set the proxy's `general_settings` to `{"alerting": ["email"]}` and enabled email on the proxy's alerting instance.
3. Built a key creation response the same way LiteLLM's key generation helper does: the raw test key `sk-TESTRAWKEY0123456789` in the `key` field, its SHA-256 hash in `token_id`, and then `token` set to `token_id`.
4. Called `KeyManagementEventHooks.send_key_created_email(response, await_delivery=True)`, the function that the key generation endpoint calls.
5. Parsed the delivered message and checked its HTML part for the raw key, the hash and the placeholder text.

There was no database. The harness stubbed the recipient lookup, which normally reads the user's email address from Postgres, and set a placeholder database client object so that lookup would run. Nothing else in LiteLLM was replaced. No enterprise email logger was configured, so the code fell through to the open source path in both versions.

Results:

| Version | Opt-out value | Email contains |
|---|---|---|
| 1.115.1 | not set | SHA-256 hash |
| 1.115.1 | `false` | SHA-256 hash |
| 1.116.0 | not set | usable key |
| 1.116.0 | `false` | placeholder text |

In 1.115.1, `EMAIL_INCLUDE_API_KEY` had no effect on this path: the variable does not appear anywhere in the 1.115.1 `litellm` package. In 1.116.0, the default run delivered the raw test key, and setting the variable to `false` replaced it with "[Key hidden for security - retrieve from dashboard]".

## Only "false" disables it

The PR states that only `EMAIL_INCLUDE_API_KEY=false` hides the key, and that `0`, `no` and `off` are not recognized. It says nothing about letter case. We tested this against 1.116.0 with the same harness:

| Value | Key in email |
|---|---|
| `false`, `False`, `FALSE` | no |
| `" false"` (leading space) | no |
| `0` | yes |
| `no` | yes |
| `off` | yes |

The parsing goes through LiteLLM's `get_secret_bool`, which converts the string with a `str_to_bool` helper. In our runs, letter case and a leading space did not matter, but `0`, `no` and `off` left the key in the email. We tested environment variables set directly in the shell. We did not test how Helm, Docker Compose or other tools render these values before they reach the process.

## The enterprise path already included the key

The `litellm-enterprise` package's `base_email.py` reads the same variable with `default_value=True` in both its key-created and key-rotated email functions. That code is present in `litellm-enterprise` 0.1.96, the version installed alongside LiteLLM 1.115.1. So for proxies that send mail through an enterprise email logger, including the usable key by default is not new in 1.116.0. What 1.116.0 changes is the open source `alerting: ["email"]` path.

LiteLLM's email documentation lists `EMAIL_INCLUDE_API_KEY` with a default of `true` in its environment variable list, in a section on hiding API keys in emails, and in a customization table under a note that email branding requires an Enterprise license. As of 2 January 2027, the page does not say whether the open source `alerting: ["email"]` path reads the variable. In the 1.116.0 code, it does.

## Which releases have the change

We checked four wheels downloaded from PyPI on 2 January 2027.

| Version | PyPI upload (UTC) | Open source email |
|---|---|---|
| 1.115.1 | 25 Dec 02:09 | hash |
| 1.116.0 | 29 Dec 23:56 | usable key |
| 1.108.36 | 30 Dec 01:19 | hash |
| 1.117.0rc1 | 30 Dec 02:16 | usable key |

In 1.108.36, a patch release on an older line published after 1.116.0, the open source path still fills the key field from the token, which is the hash; `EMAIL_INCLUDE_API_KEY` does not appear in that `litellm` package. The 1.117.0 release candidate carries the same helper and default as 1.116.0. The `v1.116.0` tag in the BerriAI/litellm repository points to commit `ebddb944`.

## What we did not test

We did not run a full proxy with a Postgres database, so we did not call `POST /key/generate` over HTTP or use the admin UI switch. We did not test the enterprise email loggers end to end; our statements about them come from reading the package code. We did not test delivery over a real SMTP relay with STARTTLS. We did not test whether the 1.115.1 hash is accepted as a credential; the 401 result comes from the PR's QA notes. We did not check LiteLLM's Docker images.

## What to check before upgrading

If your proxy config has `alerting: ["email"]`, or you use an enterprise email logger, decide whether virtual keys should travel by email. Email is stored in mailboxes, forwarded, indexed by mail search and backed up, and anyone who can read the message can use the key until it is revoked or expires.

- To keep keys out of email, set `EMAIL_INCLUDE_API_KEY=false` on every proxy instance before upgrading to 1.116.0 or later. Use the word `false`; do not use `0`, `no` or `off`.
- Confirm the setting after the upgrade with a test key sent to an address you control.
- If you already upgraded without the setting and created keys with `send_invite_email: true`, the emails sent since then contain working keys. Review which keys were emailed and rotate any whose mailbox you do not trust.
- Check automation that calls `/key/generate` or `/team/key/bulk_generate` with `send_invite_email: true`. Before 1.116.0, those calls sent a hash on the open source path; now they send the key.

A quick way to see whether an installed LiteLLM has the new helper:

```bash
python -c "import importlib.metadata as m, litellm.integrations.SlackAlerting.slack_alerting as s; print(m.version('litellm'), hasattr(s, '_key_shown_in_email'))"
```

In our environments this printed `1.115.1 False` and `1.116.0 True`. `True` means the open source email path reads `EMAIL_INCLUDE_API_KEY` and includes the key by default.

## Other 1.116.0 changes that affect spend

Several of the 31 breaking changes change billing, which matters for anyone using LiteLLM budgets or chargeback.

- Deployments with custom pricing now bill the total cost a provider returns, when one is returned. The release notes give `litellm_settings.custom_pricing_overrides_provider_returned_cost: true` to keep the custom price.
- When only some custom token rates are set, the unset rates are billed at LiteLLM's cost map rates instead of $0. Setting a rate to `0` keeps it free.
- Deployments with `model_info.base_model` bill the provider's returned total cost, and a returned total of 0 bills $0.
- Hugging Face deployments with a configured price now bill that price, so keys or teams with budgets may start receiving `budget_exceeded` (HTTP 422) errors.

Each item is listed with its PR number in the release notes. We did not test these billing changes.

## FAQ

**What changed about emails in LiteLLM 1.116.0?**

With `alerting: ["email"]`, the key-created email now contains the usable virtual key. In 1.115.1 the same email contained the key's SHA-256 hash.

**How do I stop LiteLLM from emailing API keys?**

Set `EMAIL_INCLUDE_API_KEY=false` on every proxy instance. In our tests, `false` in any letter case worked, and `0`, `no` and `off` did not.

**Is this a vulnerability with a CVE?**

LiteLLM presents it as an intended behavior change: it is listed under breaking changes in the 1.116.0 release notes, and the PR describes it as a fix. Neither names a CVE or security advisory. We did not search every advisory database.

**Does the email go out for every new key?**

No. It goes out only when email is configured and the key is created with `send_invite_email: true`, either through the admin UI switch, the API, or bulk team key creation.

**Did enterprise email integrations already send the key?**

Yes, by default. The `litellm-enterprise` package read `EMAIL_INCLUDE_API_KEY` with a default of true before 1.116.0, in both key-created and key-rotated emails.

**Which versions include the change?**

Of the versions we checked, 1.116.0 and 1.117.0rc1 include it. 1.115.1 and 1.108.36 do not.

**Was the old hashed value usable as a key?**

According to the QA notes in PR #58887, no: the proxy returned 401 when the hash was used. We did not test this ourselves.

**I upgraded already. What should I do?**

Set the variable to `false`, then review keys created with `send_invite_email: true` since the upgrade and rotate any that were sent to mailboxes you do not control or trust.

*Sources: [LiteLLM v1.116.0 release notes](https://docs.litellm.ai/release_notes/v1.116.0/v1-116-0), [BerriAI/litellm PR #58887](https://github.com/BerriAI/litellm/pull/58887), [LiteLLM email notifications documentation](https://docs.litellm.ai/docs/proxy/email), [litellm on PyPI](https://pypi.org/project/litellm/), [BerriAI/litellm releases](https://github.com/BerriAI/litellm/releases)*
