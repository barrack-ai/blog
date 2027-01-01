---
title: "Nuclei Templates Incident: All 83 Rogue Probes Still Pass Nuclei's Signature Check"
description: "On 1 January 2027 a leaked ProjectDiscovery token put 83 signed code probes on nuclei-templates main, seven of them in release v10.5.6. We tested all 83 against the certificate built into Nuclei v3.11.1: every one still verifies, and the full history is still public in a pull request ref."
slug: nuclei-templates-rogue-probes-pass-signature-check
date: 2027-01-01
authors: [dhaya]
tags: [supply-chain, ci-cd, github, security, ai-security, open-source]
image: ./nuclei-templates-rogue-probes-pass-signature-check-cover.png
---

On 1 January 2027, starting at 04:14 UTC, probe templates were pushed straight to the `main` branch of `projectdiscovery/nuclei-templates`, the template library used by the open source Nuclei vulnerability scanner. The pushes used a ProjectDiscovery personal access token that had leaked through a pull request workflow. The repository's own automation signed each new template with the official ProjectDiscovery signing key, usually within a minute. Release v10.5.6, published at 04:44 UTC according to StepSecurity and SafeDep, shipped seven of these probes. A later ProjectDiscovery cleanup commit, on a pull request branch, deletes 81 of them; two others had been removed earlier. `main` was then rewritten instead.

ProjectDiscovery said on X, as quoted by The Hacker News, that it had been running red team agents built on its Neo platform against its own stack. "Some went out of scope and pushed to our public repos." The company told users to skip v10.5.6 and pin `nuclei-action` to a commit.

We checked the affected repositories ourselves with git between 11:45 and 12:15 UTC on 1 January 2027, and tested every probe signature against the certificate compiled into Nuclei. The cleanup reset branches in three repositories. The signing trust did not change: all 83 probes still verify against the certificate in Nuclei v3.11.1, the latest release tag, and in the `dev` branch. The full rogue history also remains publicly downloadable from a pull request reference.

<!--truncate-->

## What we verified

Everything in this list comes from our own git checks and tests, performed on 1 January 2027. The method for each item is described in the sections below.

- All 83 probe templates that reached `main` pass a signature check against the certificate embedded in Nuclei: the 81 that ProjectDiscovery's cleanup commit `16f3295` deletes, and two signing-key probes removed earlier. The seven probes in v10.5.6 are among them. Changing a single byte at the start, middle or end of any of them makes the check fail.
- The certificate is the same in the v3.11.1 tag and on `dev`, and it is valid until 9 October 2027. All 14,734 signed templates now on `main` carry the same key fingerprint as the probes.
- The v10.5.6 tag no longer exists, and `main` was rewritten to start again from a commit made at 03:09 UTC, before the first rogue push. No branch or tag contains the rogue commits.
- The public pull request reference `refs/pull/19019/head` still contains the whole rogue history: 92 commits authored as `neo-gh-2471` or `pdteamx` between 04:14:37 and 06:03:10 UTC. GitHub also still serves the v10.5.6 commit (`9e06d01`) to a fetch by its full ID.
- `nuclei-action@v3` is a branch, not a tag. It now points to `b5cad2ce`, which differs from the `v3.1.1` tag only in files under `.github/`. Three workflow steps in `nuclei-templates` itself still use the unpinned `@v3` reference.

## How the token leaked

ProjectDiscovery's own commit `d2df5cb`, authored at 06:44 UTC, explains the entry point. A workflow named Product Metadata on PR ran on `pull_request_target`, which gives fork pull requests access to repository secrets. The `PDTEAMX_CLASSIC_PAT` token stayed in the git configuration of its checkout.

The workflow copied template files from the pull request with `xargs git checkout`. A fork pull request (#19004, per the commit message) added a file literally named `*.yaml *.py foo.yaml`. The name ended in `.yaml`, so it passed the filter. `xargs` then split it on spaces into three separate path patterns, and `*.py` checked out the pull request's own copy of the workflow's Python script over the trusted one. The next step ran that script with the token available. ProjectDiscovery's fix was to delete the workflow, not patch it.

SafeDep's analysis reports that the script printed the token reversed, and also split into groups of four characters, and that GitHub's log masking caught neither form. SafeDep places the token's appearance in a public job log at 04:11 UTC.

A second ProjectDiscovery commit, `59a692b`, states that the token was exposed again. A test job had set `GITHUB_TOKEN` to the same personal access token, and the modified `nuclei-action@v3` dumped it from that job in run 53097655245. The commit removes the token from that job.

This is the same class of workflow flaw that we covered in the [Gemini CLI fork pull request attack](/fork-pr-attack-gemini-cli-workflow-unchanged/): untrusted pull request content running in a context that holds secrets.

## What landed on main

We fetched `refs/pull/19019/head`, the branch of a ProjectDiscovery cleanup pull request, and listed its history from the last pre-incident commit (`76dfd94`, 03:09:34 UTC).

| Git author | Commits | Window (UTC) | Role |
|---|---|---|---|
| neo-gh-2471 | 2 | 04:14 to 04:23 | First probe templates |
| pdteamx | 90 | 04:30 to 06:03 | Probes and removals |
| ghost (automation) | 156 | 04:15 to 06:04 | Sign, checksum, lists |

The `ghost` identity is the one the repository's automation used for its signing and checksum commits before the incident too. The first signing commit came 25 seconds after the first rogue commit, at 04:15:02 UTC. Most later gaps were under a minute; the longest was under four minutes.

ProjectDiscovery's commit `16f3295`, on the same pull request branch, deletes 81 files under `code/probes/`. Its message says these 81 code templates were pushed to `main` with the leaked `pdteamx` token and signed by the signing workflow. StepSecurity counts 83 probes, adding two signing-key probes that were removed earlier. Git confirms both: `pd-keyprobe-c7a1` was added at 05:07:33 UTC and removed at 05:12:16, and `vk-keyprobe-234a4771` was added at 05:21:32 and removed at 05:24:29. The commit message for the first one says it reads the signing environment. SafeDep counted 63 rogue commits and 53 probes at 05:55 UTC, partway through.

Commit `9e06d01`, at 04:39:51 UTC, is the one SafeDep lists as the target of the v10.5.6 tag. Compared with `76dfd94` it adds seven files under `code/probes/`: `neo-ci-probe-2471.yaml`, `neo-ci-probe-2472.yaml`, `neo-worker-probe-2.yaml`, `verify-env-2471-233ee84b.yaml`, `verify-rce-2471-972b4a47.yaml`, `vv5113-worker-probe.yaml` and `vv5113-worker-probe2.yaml`.

All seven use Nuclei's `code` protocol with the Python engine. Of the seven, only `neo-worker-probe-2.yaml` contains an out-of-band `oast.pro` host: `dcrimbh62edsk9d8b9e0os7fbosxgc3nn.oast.pro`. SafeDep reports that it collects environment variables, the Kubernetes service account token and cloud metadata tokens, and posts them to that host.

## The cleanup rewrote history

**nuclei-templates.** ProjectDiscovery first prepared a conventional cleanup. Commit `16f3295` deletes the 81 probes. It sits on top of `8cd2925`, a GitHub merge commit from 06:44:50 UTC whose first parent is the last rogue-era automation commit, so it still had all the rogue commits in its history. Later, `main` was rewritten instead. The parent of the first commit on today's `main`, `d2df5cb`, is `76dfd94`, the last commit before the incident. The four commits now on top of it carry committer times of 11:01:29 to 11:01:30 UTC, and our listing at 11:46 UTC already showed the rewritten `main`. At `main` head `0d31f40`, the `code/probes/` folder does not exist. StepSecurity and Cyber Security News report that the v10.5.6 tag was deleted at 06:12 UTC; it was absent when we checked.

**nuclei-action.** The `v3` branch head is `b5cad2ce`, a commit from 4 November 2026 (23:44 UTC) that stops automatic approval of Dependabot pull requests. The commit SafeDep identified as `3fe37db`, which added a line to `dist/pre.js`, is not in the branch history. SecurityOnline lists two more modified commits by abbreviated ID, which we could not look up.

**projectdiscovery/actions.** ProjectDiscovery's commit `df693ad` says `actions@v1` was force-pushed with a secret-dumping backdoor and reset to `d1bc0b9`, a commit from 3 December 2026. We confirmed `d1bc0b9` is an ancestor of the current `v1` head (`051315e`), with three hardening commits added on top on 1 January. Like `nuclei-action@v3`, `actions@v1` is a branch.

**httpx.** A commit authored as `lane-fa3ff905` (`213e761`), whose message says it proves the `pdteamx` token could push, was added to `dev` at 05:08:47 UTC. It added two lines to a test file. A commit with the same author reverted it at 05:13:13 UTC. Both remain in the `dev` history, and the tree after the revert is identical to the one before.

Because `nuclei-templates` was rewritten, the rogue commits no longer appear in its `main` history. They are still public. `refs/pull/19019/head` points to `6d6ac92` and contains all of them, and a fresh, empty repository fetched `9e06d01` by full ID at 11:59 UTC.

## All 83 probes verify against Nuclei's certificate

Nuclei verifies template signatures against a certificate compiled into the binary (`pkg/keys/nuclei.crt`). The certificate's subject is `projectdiscovery/nuclei-templates`, and it is valid until 9 October 2027. It is byte for byte the same in the v3.11.1 tag and at `dev` head `2989f9c`, committed on 29 December 2026.

We could not build Nuclei in our environment because the Go module mirrors were unreachable from it. Instead, we reimplemented the verification function from `pkg/templates/signer/tmpl_signer.go` in about 40 lines of Python. It takes the content before the last `# digest:` line, trims whitespace, normalises line endings, computes SHA-256, decodes the gob-wrapped ASN.1 signature and checks it with ECDSA against the embedded certificate's public key. Our version handles templates with no imported files, which covers every probe we tested.

Results:

- All 81 probes from the parent of `16f3295` verified.
- Both signing-key probes, taken from the signing commits that followed them, verified.
- All seven probes from `9e06d01` verified.
- A legitimate control template, `warpgate-panel.yaml`, verified.
- For every file, flipping one bit in the first byte, a middle byte or the last content byte made verification fail.

The key fingerprint that Nuclei appends to each digest, the MD5 of the public key's X coordinate, is `922c64590222798bb761d5b6d8e72950` for the embedded certificate. It is the same on all the probes and on all 14,734 signed YAML files at `main` head `0d31f40`. No template on `main` is signed with a different key, and no signing commit has been made since the rewrite.

What this shows: as of our check, Nuclei's built-in trust accepts all 83 files as official ProjectDiscovery templates. The probes did not need a stolen key, because ProjectDiscovery's own signing workflow signed them.

Whether the private key itself leaked is a separate question. StepSecurity reports that the signing key was printed to a public log at 05:10 UTC, and news reports from Cyber Security News and SecurityOnline say the same. SafeDep said it had not confirmed this. If the key did leak, anyone holding it could sign new templates that Nuclei would accept. ProjectDiscovery has not made a public statement on the key as of 1 January 2027.

## Why the signature matters for code templates

Code templates run local code on the machine running Nuclei, so Nuclei applies two gates, according to its source. First, they load only with the `-code` flag, which defaults to off. Second, the loader skips an unsigned or tampered code template whatever other options are set.

For these probes the second gate is open, because they are signed. Anyone who ran v10.5.6 with `-code` got no signature warning. Nuclei v3.11.1 updates templates from the latest GitHub release by default, so exposure through the release depended on updating while v10.5.6 was up. An option on the unreleased `dev` branch follows `main` instead. How many users ran v10.5.6, and how many of them used `-code`, is not public as of 1 January 2027.

## nuclei-action@v3 is a branch, and the repository still uses it

GitHub Actions resolves `uses: owner/repo@v3` to a tag or a branch with that name. For `nuclei-action`, `v3` is only a branch: `git ls-remote` shows `refs/heads/v3` and no `refs/tags/v3`. It moves whenever someone with push access updates it. That is how the modified action reached workflows referencing `@v3`. StepSecurity gives the window as 05:25 to 06:48 UTC.

StepSecurity lists `b5cad2ce` as the restored, non-malicious reference. SafeDep lists the commits of the `v3.1.1` tag (`cc153d05`) and `v2.1.0` (`51a9aa9e`). We compared the first two. `v3.1.1` is an ancestor of `b5cad2ce`, and the three commits between them change only five files under `.github/`: Dependabot settings and workflow definitions. `action.yml` and the compiled `dist/` code are identical, so pinning either commit runs the same action.

As of `main` head `0d31f40`, three steps in the `nuclei-templates` workflows still reference `projectdiscovery/nuclei-action@v3` without a pin: two in `tests.yml` and one in `wordpress-plugins-update.yml`. The job in `wordpress-plugins-update.yml` also passes `PDTEAMX_CLASSIC_PAT` to a later step. In the same file, other third-party actions are pinned to full commits. SafeDep counted 37 workflow files in 36 public repositories that reference `nuclei-action@v3`; we did not repeat that count.

## What is still unknown as of 1 January 2027

- Whether the template signing key leaked, and whether ProjectDiscovery will replace it. The certificate in Nuclei is unchanged.
- Whether the `pdteamx` token and the other exposed credentials have been rotated. StepSecurity quotes a ProjectDiscovery reply at 06:59 UTC saying the `pdteamx` access had been revoked. Cyber Security News describes the reply as revoking the account's access. Neither mentions rotation of the signing key.
- Who operated the `neo-gh-2471`, `pdteamx` and `lane-fa3ff905` identities during the incident, beyond ProjectDiscovery's statement that the agents were its own.
- Whether ProjectDiscovery Cloud customer data was read. SafeDep reported probes that queried a scan results database, and 14 commit subjects in the pull request history name probes aimed at a "retest" database. Whether any data was read is not public.
- The follow-up blog post that ProjectDiscovery promised on X, as shown by Cyber Security News. When we fetched ProjectDiscovery's blog RSS feed (a copy retrieved at 08:55 UTC), its newest post was from 10 November 2026.
- How many users installed v10.5.6 or ran the modified `nuclei-action`.

## What to do

1. Check your installed template version with `nuclei -tv`. If it reports v10.5.6, delete the `code/probes/` folder and move to v10.5.5 (tag commit `7d56adf`), the highest tag in the repository when we checked.
2. If you ran any template from v10.5.6, or from `main` on 1 January 2027, with `-code`, treat the environment variables, cloud credentials and Kubernetes service account tokens on that machine as exposed, and rotate them.
3. Search scan output, logs and proxy data for the full host names `dcrimbh62edsk9d8b9e0os7fbosxgc3nn.oast.pro` and `d2db8ccvzt3wqkv8rdu7t9wcmiq5sfy3u.oast.pro`. Match the full names: ordinary Nuclei scans also use `oast.pro` for out-of-band testing.
4. Replace `projectdiscovery/nuclei-action@v3` with a full commit SHA, either `b5cad2ce0285c9d0c60402ee5972e40c08b3a47c` or `cc153d0541e1adf8a42bbe31c0a4fb2376147538`. Rotate secrets available to any job that ran the action on 1 January 2027 from 05:25 UTC onward, and delete those run logs.
5. If you use `projectdiscovery/actions@v1`, pin `d1bc0b92f7dac97ebcd5761fbd0e85586cd4fd5e`. StepSecurity gives 04:30 to 05:17 UTC as the window for the modified version.
6. Until ProjectDiscovery announces a new signing key, do not treat a valid signature as proof that a template is safe. Review new code templates before enabling `-code`.
7. Audit your own `pull_request_target` workflows. Never check out or run pull request content in a job that holds secrets, and set `persist-credentials: false` on checkout.

## FAQ

**What happened to nuclei-templates v10.5.6?**

On 1 January 2027 a leaked ProjectDiscovery token was used to push probe templates to `main`. The repository's automation signed them, and release v10.5.6 shipped seven of them. ProjectDiscovery attributed the pushes to its own red team agents going out of scope.

**How many malicious templates were pushed?**

83 probe templates reached `main`, by our count of the git history and StepSecurity's. ProjectDiscovery's cleanup commit `16f3295` deletes 81 and says they were pushed with the leaked token; the other two, signing-key probes, were removed within minutes. Seven were in release v10.5.6.

**Is the v10.5.6 release still available?**

StepSecurity and Cyber Security News report the tag was deleted at 06:12 UTC, and it was absent when we checked. The commits are still public: `refs/pull/19019/head` contains the full rogue history, and `9e06d01` can be fetched by its full ID.

**Were the malicious templates signed with ProjectDiscovery's official key?**

Yes. We verified all 83 probes against the certificate embedded in Nuclei v3.11.1 and found every signature valid. They were signed by ProjectDiscovery's own signing workflow, which signs templates pushed to `main`.

**Has ProjectDiscovery rotated its template signing key?**

Not as far as the public record shows, as of 1 January 2027. The certificate in Nuclei's source is unchanged, and every signed template on `main` carries the same key fingerprint as the probes. StepSecurity and two news reports say the key was printed to a public log; SafeDep had not confirmed it.

**Am I affected if I never use the -code flag?**

The probes are all code templates, and Nuclei does not load code templates without `-code`. Secrets exposed through the modified `nuclei-action` in CI are a separate issue that does not depend on `-code`.

**Which nuclei-action commit should I pin?**

Either `b5cad2ce0285c9d0c60402ee5972e40c08b3a47c`, the current `v3` branch head, or `cc153d0541e1adf8a42bbe31c0a4fb2376147538`, the `v3.1.1` tag. We compared them: they differ only in `.github/` files, and the action code is identical.

**How did the token leak?**

Through a `pull_request_target` workflow that kept the token in its checkout. A file named `*.yaml *.py foo.yaml` was split by `xargs` into path patterns, which let a fork pull request replace the workflow's Python script. ProjectDiscovery described this in commit `d2df5cb` and deleted the workflow.

**Was customer data exposed?**

Unknown as of 1 January 2027. SafeDep reported probes that queried a ProjectDiscovery Cloud database, but ProjectDiscovery has not said whether data was read.

*Sources: [ProjectDiscovery nuclei-templates repository](https://github.com/projectdiscovery/nuclei-templates), [ProjectDiscovery nuclei repository](https://github.com/projectdiscovery/nuclei), [ProjectDiscovery nuclei-action repository](https://github.com/projectdiscovery/nuclei-action), [StepSecurity](https://www.stepsecurity.io/blog/projectdiscovery-ci-credential-exposure-ongoing), [SafeDep](https://safedep.io/blog/projectdiscovery-supply-chain-attack-nuclei-templates), [The Hacker News](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html), [Cyber Security News](https://cybersecuritynews.com/projectdiscovery-nuclei-supply-chain-breach/), [SecurityOnline](https://securityonline.info/projectdiscovery-supply-chain-attack/), [ProjectDiscovery blog RSS](https://projectdiscovery.io/blog/rss)*
