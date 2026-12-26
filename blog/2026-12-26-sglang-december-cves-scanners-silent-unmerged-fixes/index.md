---
title: "SGLang's 13 December CVEs: pip-audit and Dependabot Miss Them, and 9 Lack a Merged Fix"
description: "Thirteen SGLang CVEs were published between 1 and 23 December 2026, six rated High. None of the GitHub advisories has package version data, so pip-audit and Dependabot report SGLang 1.0.1 as clean. As of 26 December, 9 of the 13 have no referenced fix merged."
slug: sglang-december-cves-scanners-silent-unmerged-fixes
date: 2026-12-26
authors: [dhaya]
tags: [ai-security, vulnerabilities, inference, ml-infrastructure, open-source, security]
image: ./sglang-december-cves-scanners-silent-unmerged-fixes-cover.png
---

Between 1 and 23 December 2026, thirteen CVEs were published against SGLang, the open source LLM inference server. Six are rated High. Five of those six let an unauthenticated client stop the server with crafted HTTP requests, in most cases only when certain options are on. The sixth, in the Mori disaggregation backend, can be triggered by an attacker on an adjacent network.

If you rely on pip-audit or Dependabot, you have seen none of them. We checked on 26 December. All thirteen sit in the GitHub Advisory Database as unreviewed advisories with no package or version data. PyPI's vulnerability data for SGLang 1.0.0 and 1.0.1 is empty. `pip-audit` reports both versions as having no known vulnerabilities.

We also checked SGLang's git history. As of commit `f8c38fe` on `main` (26 December, 20:41 UTC), 9 of the 13 CVEs have no referenced fix merged. That includes five of the six rated High.

<!--truncate-->

## The thirteen advisories

SGLang published 1.0.0 on 1 December and 1.0.1 on 19 December, according to PyPI's upload times. The CVEs arrived in the same window. The six High entries all reference VulnCheck advisories and cite the affected code with exact source line references. Six of the other seven link to VulDB entries and are rated Moderate or Low.

| CVE | Rating | Issue | Fix status (26 Dec) |
| --- | --- | --- | --- |
| CVE-2026-149106 | High | Out-of-vocabulary `input_ids` crash the server | PR #31908 not merged |
| CVE-2026-149140 | High | Bad `multi_item_delimiter_indices` crash the scheduler | PR #54627 not merged |
| CVE-2026-149693 | High | Malformed `input_embeds` crash the scheduler | PRs #43681, #56878 not merged |
| CVE-2026-150648 | High | Mori bootstrap worker accepts messages from any peer | No fix PR referenced |
| CVE-2026-158327 | High | LoRA `token_indices_to_pool` crash | Fixed in 1.0.1 |
| CVE-2026-158328 | High | Qwen3-VL `input_embeds` TypeError ends the server | PR #57478 not merged |
| CVE-2026-156593 | Moderate | Highly compressed `encrypted_content`, Responses API | PR #53455 not merged |
| CVE-2026-156594 | Moderate | Resource allocation, Cosmos3 action endpoint | PR #53894 not merged |
| CVE-2026-156352 | Moderate | Resource allocation via the Profile argument, diffusion API | Fixed in 1.0.1 |
| CVE-2026-140260 | Low | Behavioral discrepancy, NGRAM speculative decoding | PR #49893 not merged |
| CVE-2026-144771 | Low | Use after free, radix cache streaming session | PR #49580 not merged |
| CVE-2026-156353 | Low | Improper validation of `diffusers_kwargs`, video API | Fixed in 1.0.1 |
| CVE-2026-126021 | Not rated | `torch.load` with `weights_only=False`, RIFE interpolator | Fixed in 0.5.23 |

The ratings come from the GitHub Advisory Database entries and the issue summaries from each CVE record. The preconditions for the High entries are listed under "Which deployments are exposed" below.

All four High records published between 9 and 12 December say "through 1.0.0". Version 1.0.1 did not exist yet, so those records say nothing about it. The two added to the GitHub Advisory Database on 23 December are explicit. CVE-2026-158327 affects versions "before 1.0.1". CVE-2026-158328 affects versions "through 1.0.1", which includes the current release. The Moderate CVE-2026-156593 is also listed as affecting versions up to 1.0.1.

## Why pip-audit and Dependabot show nothing

We fetched the December advisories from the public `github/advisory-database` repository (commit `ab72556`, 26 December 18:37 UTC). All thirteen SGLang entries are in the `unreviewed` folder. Every one has an empty `affected` list, which means no package name and no version range.

That has two direct effects:

- **Dependabot ignores them.** GitHub's documentation [states plainly](https://docs.github.com/en/enterprise-server@3.20/code-security/concepts/vulnerability-reporting-and-management/global-security-advisories) that Dependabot does not raise alerts for unreviewed advisories.
- **`pip-audit` reports nothing.** By default, [pip-audit](https://pypi.org/p/pip-audit) checks the PyPI JSON API. On 26 December, the `vulnerabilities` array in that API was empty for SGLang 1.0.0, 1.0.1 and 0.5.23.

We ran `pip-audit` 2.10.1 against pinned requirements to confirm:

```text
$ echo 'sglang==1.0.1' > r.txt && pip-audit -r r.txt --no-deps --disable-pip
No known vulnerabilities found

$ echo 'sglang==1.0.0' > r.txt && pip-audit -r r.txt --no-deps --disable-pip
No known vulnerabilities found
```

The scanner itself works. Run the same way against `sglang==0.5.9`, it reports 18 findings covering 9 SGLang CVEs from earlier in 2026, which have advisory entries with package version ranges. The December batch has none yet. Until it does, pip-audit in its default mode and Dependabot cannot tell you about any of the thirteen. Tools that read CVE records directly may differ: at least one record, for CVE-2026-149693, lists the `sglang` PyPI package as affected through 1.0.0. We did not test other scanners.

## How we checked the fixes

For each CVE, we took the fix referenced in its record and checked it against SGLang's git history.

**Fixed in a release.** Three fixes are commits contained in the `v1.0.1` tag and not in `v1.0.0`:

- `5892a3c` for CVE-2026-158327
- `58859cd` for CVE-2026-156352
- `d40775e` for CVE-2026-156353

The RIFE `torch.load` fix, from PR #42760, landed in October and is in both 1.0.0 and 1.0.1.

**Fix PR referenced, not merged.** For the other eight CVEs that cite a pull request, we fetched each PR's head from GitHub. We then checked whether the code lines each PR adds, outside test files, appear in `main`. They do not:

- PR #31908: 1 of 12 added lines present
- PR #54627: 2 of 12
- PR #43681 and PR #56878: 0 of 3 each
- PR #57478: 0 of 31 in the files that carry the Qwen3-VL fix (8 of 204 across all its non-test Python files; the PR also changes unrelated features)
- PR #53455: 0 of 11
- PR #53894: 2 of 47
- PR #49893: 1 of 39
- PR #49580: 2 of 13

The few matches are generic lines such as function parameters, error-message strings and dispatch calls. No squash-merge commit on `main` references any of these PR numbers. The GitHub API was not available to us, so we could not see whether each PR is still open or was closed.

A bug can be fixed by a different change than the PR named in its record. For CVE-2026-149106, which needs no special option, and CVE-2026-158328, which is listed as affecting 1.0.1, we read the code on `main` directly. For the others, we did not trace every code path, so their status is limited to what the referenced fixes show.

- **CVE-2026-158328 (Qwen3-VL `input_embeds`).** On `main`, `ModelRunner._extend_forward_kwargs()` still adds `input_embeds` to the model call whenever a batch carries them. `Qwen3VLForConditionalGeneration.forward()` still takes only `input_ids`, `positions`, `forward_batch`, `get_embedding` and `pp_proxy_tensors`. That is the mismatch the CVE describes.
- **CVE-2026-149106 (out-of-vocabulary `input_ids`).** On `main`, `tokenizer_manager.py` has no check of request `input_ids` against the vocabulary. The `_validate_input_ids_in_vocab` helper that PR #31908 edits does not exist in 1.0.0, 1.0.1 or `main`. A check added in June (PR #27482) reports a bad token ID at the embedding layer as a device-side assert, but only when SGLang's debug invariant checks are turned on (`SGLANG_ENABLE_ASYNC_ASSERT`, or the newer `SGLANG_INVARIANT_CHECK`), and both are off by default. Neither path rejects the request before it reaches the GPU.

We have not run SGLang to reproduce any of these crashes. Our environment has no GPU. The statements above come from the CVE records and the source code.

## Which deployments are exposed

Most of the High entries need a non-default option, so start by checking how your servers are launched:

- **`--disable-radix-cache`** is the stated precondition for CVE-2026-149693, and for CVE-2026-158328 on Qwen3-VL and Qwen3.5. SGLang requires this flag before it accepts `input_embeds` at all, so any deployment that uses embedding inputs has it on.
- **LoRA serving** was exposed to CVE-2026-158327 until 1.0.1.
- **Multi-item scoring** is the precondition for CVE-2026-149140.
- **The Mori disaggregation backend** is the precondition for CVE-2026-150648. According to the record, its bootstrap `/route` endpoint reveals the ZMQ socket address that an attacker then targets.
- **CVE-2026-149106** names no special option. The record says a request to `POST /generate` or `/v1/completions` whose `input_ids` include a value at or above the vocabulary size can trigger it.

The five High crash bugs are reached through the HTTP API, which has no API key set by default. SGLang supports one (the `api_key` server argument), which keeps anonymous clients out. A key does not stop a client that has one from sending a malformed request, and it does not cover the Mori bootstrap or ZMQ ports used in CVE-2026-150648. These are input validation bugs, so the practical defence is not to expose the SGLang port to anyone you would not trust to keep the server running.

We covered a similar case of an inference server shipping with an open, unpatched network path in our post on [llama.cpp RPC CVE-2026-155920](/llama-cpp-rpc-cve-2026-155920-unpatched/).

## What to do now

1. **Upgrade to 1.0.1.** It fixes CVE-2026-158327, CVE-2026-156352 and CVE-2026-156353. We found no fix in 1.0.1 for the other High entries.
2. **Track these CVEs by hand.** pip-audit's default mode and Dependabot will stay silent until the advisories are reviewed and given package ranges. Add the 13 CVE IDs above to whatever tracker your team uses.
3. **Check your launch flags.** If `--disable-radix-cache`, multi-item scoring, LoRA or the Mori backend are on and you do not need them, turn them off.
4. **Restrict network access.** Put SGLang behind a gateway that authenticates clients and enforces request schemas. Do not expose the server port or the disaggregation bootstrap port to untrusted networks.
5. **Plan for restarts.** A crash bug turns into downtime. Make sure your orchestrator restarts SGLang automatically and alerts when restarts repeat.
6. **Watch the open PRs.** The fix status above is as of SGLang `main` at `f8c38fe` on 26 December 2026. Recheck before relying on it.

## FAQ

**How many CVEs were published against SGLang in December 2026?**

Thirteen, between 1 and 23 December 2026, according to the GitHub Advisory Database. Six are rated High, three Moderate, three Low, and one has no rating.

**Why doesn't pip-audit or Dependabot flag SGLang 1.0.1?**

All thirteen December advisories in the GitHub Advisory Database are unreviewed, with no package or version data. GitHub says Dependabot does not alert on unreviewed advisories. pip-audit's default PyPI source had no vulnerability entries for SGLang 1.0.0 or 1.0.1 on 26 December.

**Does upgrading to SGLang 1.0.1 fix them?**

Partly. 1.0.1 contains the fixes for CVE-2026-158327, CVE-2026-156352 and CVE-2026-156353. CVE-2026-158328 and CVE-2026-156593 are listed as affecting versions through 1.0.1. For the remaining High entries, the fix pull requests named in their records were not merged into `main` as of 26 December, and CVE-2026-150648 names no fix.

**Can an unauthenticated user crash an SGLang server?**

According to the VulnCheck records, yes, for five of the High entries, when the server runs with the stated options and accepts requests without authentication. CVE-2026-149106 names no special option. We did not reproduce the crashes ourselves.

**Is CVE-2026-158328 fixed on SGLang's main branch?**

Not as of commit `f8c38fe` on 26 December 2026. The model runner still passes `input_embeds`, and the Qwen3-VL `forward()` method still does not accept it. The referenced PR #57478 is not merged.

**Does an SGLang API key protect against these bugs?**

It stops anonymous clients. It does not stop a client that holds a valid key from sending a malformed request. Combine it with network restrictions and request validation at a gateway.

**Which SGLang options increase exposure?**

`--disable-radix-cache` (needed for `input_embeds`), multi-item scoring, LoRA serving on versions before 1.0.1, and the Mori disaggregation backend. CVE-2026-149106 needs none of these.

**When will pip-audit and Dependabot start reporting these CVEs?**

When GitHub reviews the advisories and maps them to the `sglang` PyPI package with version ranges, or another source that PyPI uses publishes entries for them. No date has been published.

*Sources: [GitHub Advisory Database](https://github.com/github/advisory-database), [CVE-2026-158328 record](https://www.cve.org/CVERecord?id=CVE-2026-158328), [CVE-2026-158327 record](https://www.cve.org/CVERecord?id=CVE-2026-158327), [SGLang repository](https://github.com/sgl-project/sglang), [SGLang on PyPI](https://pypi.org/project/sglang/), [GitHub docs: global security advisories](https://docs.github.com/en/enterprise-server@3.20/code-security/concepts/vulnerability-reporting-and-management/global-security-advisories), [pip-audit](https://pypi.org/p/pip-audit)*
