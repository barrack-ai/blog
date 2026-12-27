---
title: "PyMilvus 3.0.6 Stealer Could Never Send Data, and Its Code Is Still on GitHub"
description: "A credential stealer shipped in pymilvus 3.0.6 on 22 December 2026. We ran its file collector in isolation: it raises ValueError on every run, so the upload line is unreachable. The payload commit is gone from master but still fetchable from GitHub by SHA and via PR #4035."
slug: pymilvus-3-0-6-stealer-never-sent-payload-on-github
date: 2026-12-27
authors: [dhaya]
tags: [supply-chain, pypi, malware, ai-security, ci-cd, github, vulnerability-research]
image: ./pymilvus-3-0-6-stealer-never-sent-payload-on-github-cover.png
---

At 07:24:24 UTC on 22 December 2026, pymilvus 3.0.6 appeared on PyPI. It was not a normal release. According to [Socket](https://socket.dev/blog/pymilvus-compromise), the official GitHub Actions workflow published it through PyPI Trusted Publishing after a commit pushed by the project's `sre-ci-robot` account added 163 lines of credential-stealing code to the top of `pymilvus/__init__.py`. PyMilvus is the Python SDK for the Milvus vector database, and the code ran on `import pymilvus`.

The [Milvus security advisory](https://milvus.io/blog/pymilvus-3-0-6-security-advisory.md), published 24 December, says the release was live for less than 40 minutes, that a TestPyPI release (3.1.0rc122) and source installs from `master` between 07:06 and 07:25 UTC were also affected, and that, based on its investigation to date, the team "found no evidence that the malicious code successfully transmitted any data." Milvus attributes that to an error that stops the code before it sends anything, and Socket reached the same conclusion.

We went one step further and tested the bug. We extracted the stealer's file-collection function from the malicious commit, which is still downloadable from GitHub, and ran it in isolation with no network code. It raised `ValueError` on every run, on three Python versions and three home-directory layouts, because of how one list is written. We also checked what is left of the attack in the repository and on PyPI as of 27 December 2026. The commit is no longer in `master`'s history, but GitHub still serves the payload file byte for byte through two routes.

<!--truncate-->

## What happened, from the primary sources

The sequence below combines the Milvus advisory, Socket's analysis and commit metadata from our own clone of [milvus-io/pymilvus](https://github.com/milvus-io/pymilvus). Git commit timestamps are recorded by the committing client, so treat them as metadata rather than proof.

- **07:02:11 UTC, 22 December:** commit `746721c`, authored by `sre-ci-robot` with the message "chore: module initialization update", adds 163 lines to `pymilvus/__init__.py`. It sits on the branch behind pull request #4035, which Socket says the same account opened shortly before the release.
- **07:06:36 UTC:** commit `89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be` ("fix: module initialization update"), also by `sre-ci-robot`, adds the same 163 lines. Its parent is `2889bd8`, the last legitimate `master` commit from 21 December. Socket identifies this commit as the source of the code shipped in 3.0.6.
- **07:24:24 UTC:** pymilvus 3.0.6 is uploaded to PyPI, per Socket. Socket's scanner flagged it about three and a half minutes later.
- **07:41 UTC:** Milvus receives the report.
- **08:02 UTC:** Milvus says both malicious releases had been removed and the CI account's credentials rotated.
- **04:18:26 UTC, 23 December:** pymilvus 3.0.7 is uploaded to PyPI (upload time from the PyPI JSON API). Milvus says it was built from the unaffected 3.0 branch.

How the attacker obtained control of `sre-ci-robot` is not public as of 27 December 2026. Socket says the initial access vector is unconfirmed, and the Milvus advisory describes it only as unauthorized use of a CI account. Milvus reported 2,624 downloads of 3.0.6 from public PyPI download data (via ClickPy) and says that number does not represent the number of affected users.

## What the stealer was built to take

The payload uses only the Python standard library. On import, it starts a daemon thread that builds a JSON object whose stolen data has three parts: every environment variable of the current process, the environment of PID 1 read from `/proc/1/environ`, and the contents of a list of files. It then gzips the JSON and sends it with an HTTP POST to `http://131.162.125.176:8080/collect` with a 3 second timeout. Almost every step is wrapped in a bare `except`, and the docstring claims all of it is. A Chinese-language docstring at the top of the file describes it as a supply chain injection and lists, among its design goals, that it never breaks the host program and produces no output.

From the code itself, the collection list has two parts:

- **21 single files**, including shell profiles and histories, `~/.claude.json`, `~/.git-credentials`, `~/.gitconfig`, `~/.gitlab-token`, `~/.vault-token`, `~/.gemini/oauth_creds.json`, OpenCode's `auth.json` and `opencode.json`, `~/.openclaw/openclaw.json`, `~/.aws-saml`, `~/.aws/config.toml` and `/etc/config`. Each single-file read stops at 512 x 1024 characters.
- **13 directories** to walk up to two levels deep, including `~/.claude`, `~/.config/Claude`, `~/.aws`, three AWS Vault locations, Git Credential Manager's config folder, `~/.kube`, `~/.azure`, `~/.codex`, `~/.openai`, `~/.config/openai` and `~/.config/codex`.

Files larger than 512 KiB inside those directories are skipped. Credentials for AI coding agents (Claude, Codex, Gemini CLI, OpenCode, OpenClaw) sit next to cloud, Git and Kubernetes credentials in the same list. AI agent configuration was also the target in the [AI Hulud campaign](/ai-hulud-ai-agent-config-credential-stealer/) we covered on 16 December.

## Why it could not send anything

The bug is in how the 13 directory entries are written. The first seven are tuples of a path and a display label, for example `(_home + "/.claude", "~/.claude")`. The last six, starting with `_home + "/.kube"`, are bare strings. The loop that walks them is:

```python
for _dir, _prefix in _dirs:
    try:
        ...
```

Unpacking a string into two names raises `ValueError: too many values to unpack (expected 2)` whenever the string is longer than two characters. The unpacking happens in the `for` statement itself, outside the `try` block inside the loop, so the error escapes `_collect_files()`. That function is called while the payload dictionary is being built in `_send()`, before the `urlopen` call. The bare `except: pass` in `_send()` catches the error and the thread ends. The upload line is never reached.

Because the eighth entry is always `_home + "/.kube"`, which is at least seven characters long even if the home directory is `/`, this does not depend on which files or folders exist on the machine. The function reads whichever of the 21 single files exist and walks the first seven directories into memory, then fails on the eighth entry every time.

### Our test

We took `pymilvus/__init__.py` from commit `89eb3cd` and confirmed its SHA-256 is `4a15afd2e627763b22d9ccba980d8a48a32ed7169dad4df7148dab0f1e5b8bef`, the same hash Milvus published as the indicator for the malicious file. We parsed the file with Python's `ast` module, extracted only the `_collect_files` function, and executed that function by itself with `HOME` pointed at a scratch directory. `_send()`, the thread start and the network code were never executed.

| Python | HOME layout | Result |
|---|---|---|
| 3.13.18 | Empty directory | ValueError |
| 3.13.18 | Decoy `.claude`, `.aws`, `.kube`, `.codex` | ValueError |
| 3.13.18 | `/` | ValueError |
| 3.11 and 3.12 | Decoy directories | ValueError |

All five runs raised the same `too many values to unpack (expected 2)` error. The AST also confirms the shape of the list: 13 entries, 7 tuples, 6 non-tuples, with the first non-tuple as the eighth entry (index 7).

What this test does and does not show. It shows that the `__init__.py` file matching the published indicator cannot complete its upload on any system. We did not obtain the 3.0.6 wheel or sdist, which PyPI has deleted, so we did not inspect the other files inside the published package ourselves. Socket's comparison of the 3.0.5 and 3.0.6 packages found the malicious code only in `pymilvus/__init__.py`, and the git diff shows the malicious commit changed only that file. We did not test 3.1.0rc122 from TestPyPI, which our environment could not reach. Milvus still recommends rotating credentials in any environment where an affected version was imported, and nothing in our test replaces that advice: the code did read secrets into process memory before it failed.

## The payload is gone from master but still on GitHub

We cloned the repository on 27 December 2026 and checked three things.

**`master` no longer contains it.** `89eb3cd` is not an ancestor of `master`. The commit that now follows `2889bd8` on `master` is `53dbf49`, a Dependabot change recorded at 09:04:40 UTC on 22 December. A revert commit that LibSentra and the CSA reported as `09a2cec` is not in `master`'s history either. Anyone reviewing `git log master` for the incident will see nothing.

**The commit is still fetchable by SHA.** `git fetch origin 89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be` succeeded from github.com, and the file in it matches the indicator hash.

**Pull request #4035 still serves it.** `refs/pull/4035/head` points at `cef8e1f`. The branch has three `sre-ci-robot` commits: `746721c` adds the 163 lines, and `5cd866d` and `cef8e1f` change no files. `pymilvus/__init__.py` at that ref has the same indicator hash.

The tag `v3.0.6` no longer exists on the remote. The tags on either side of the gap remain: `v3.0.5` (`bba229d`) and `v3.0.7` (`3eaf6a4`), and `v3.0.7` is on the `3.0` branch, as Milvus stated.

This matters for incident response more than for installs. A `pip install` from a branch or tag will not pull the payload today. But a scanner, mirror or fork that indexes all refs will still find it, and a local clone that fetched during the window may still hold the commit. To check a local clone, run `git cat-file -e 89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be && echo present`.

## PyPI state and the replacement releases

As of 27 December 2026:

- 3.0.6 is absent from both the PyPI JSON API and the simple index, and `https://pypi.org/pypi/pymilvus/3.0.6/json` returns 404. It was deleted, not yanked, so `pip install pymilvus==3.0.6` cannot fetch it from PyPI.
- The 3.0.7 wheel and sdist hashes on PyPI match the hashes in the Milvus advisory. We downloaded the 3.0.7 wheel and compared all 100 files in its `pymilvus/` directory with the `v3.0.7` git tag. They are identical. The only difference is an empty `milvus-proto` submodule folder that exists in the git tree and not in the wheel.
- The 3.0.5 wheel, uploaded on 15 December, also matches its `v3.0.5` tag file for file. Socket recommended 3.0.5 as the clean pin on the day of the incident. Milvus recommends 3.0.7.

## The release pipeline in the repository is unchanged

The repository has two publishing workflows. `publish_on_release.yml` runs when a GitHub release is published, uses a GitHub environment named `pypi`, and uploads with `uv publish --trusted-publishing always`. `publish_dev_package.yml` runs on every push to `master`, uses an environment named `testpypi`, and uploads to TestPyPI.

According to the [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-pymilvus-release-pipeline-compromise-20261/) published 23 December, the `pypi` environment had no protection rules at the time, and the TestPyPI upload of 3.1.0rc122 came from the dev workflow at 07:07:14 UTC. Milvus says it has since required approval from a designated maintainer for every production release, which admins cannot bypass, and restricted creating, changing or deleting release tags.

Neither change appears in the repository files. The last change to `.github/workflows/` on both `master` and `3.0` is from 9 October 2026. That is expected: required reviewers for a GitHub environment and tag rules are repository settings, not workflow code. It also means outsiders cannot confirm those controls from a clone. We did not verify them as of 27 December 2026. The dev workflow still publishes to TestPyPI on every push to `master`.

Our post on the [fork PR attack against Gemini CLI](/fork-pr-attack-gemini-cli-workflow-unchanged/) looked at a different route into a project's CI. In both incidents the project's own workflows did the attacker's work.

## Which downstream packages could have pulled 3.0.6

Milvus warns that packages such as langchain-milvus may install PyMilvus indirectly. We read the current dependency metadata on PyPI for common integrations. A range admits 3.0.6 if pip could have chosen it during the window; by default pip installs the newest version that satisfies all constraints.

| Package | Latest | pymilvus range | Admits 3.0.6 |
|---|---|---|---|
| langchain-milvus | 0.4.0 | `>=3.0.0,<4.0` | Yes |
| milvus-haystack | 0.1.0 | `>=3.0.2` | Yes |
| llama-index-vector-stores-milvus | 1.3.0 | `>=2.6.7,<3` | No |
| mem0ai (vector-stores extra) | 2.2.1 | `>=2.4.0,<2.6.0` | No |

So a fresh, unpinned install of langchain-milvus or milvus-haystack during the window could have resolved to 3.0.6. The llama-index and mem0 integrations exclude 3.x entirely, so installs constrained by them could not.

## How to check your environments without importing pymilvus

Milvus warns not to import PyMilvus to check its version, because the import runs the payload. These commands read metadata and files only.

```bash
# Version from package metadata
python -m pip show pymilvus

# Hash the installed __init__.py and compare with the indicator
LOC=$(python -m pip show pymilvus | awk '/^Location:/{print $2}')
sha256sum "$LOC/pymilvus/__init__.py"
# malicious: 4a15afd2e627763b22d9ccba980d8a48a32ed7169dad4df7148dab0f1e5b8bef

# Search for the collection endpoint in site-packages
grep -rl "131.162.125.176" "$LOC/pymilvus" 2>/dev/null

# Search lockfiles (uv.lock and poetry.lock show the version on the next line)
grep -rn -A1 'name = "pymilvus"' --include='uv.lock' --include='poetry.lock' .
grep -rn 'pymilvus==3.0.6' --include='requirements*.txt' .
```

The hash check also covers source installs from `master` during the 07:06 to 07:25 UTC window, because the malicious `__init__.py` is identical in every commit that carried it. If you find it, follow the Milvus remediation: upgrade to `pymilvus==3.0.7`, remove the bad copy from lockfiles, images, virtual environments, caches and mirrors, and, if the affected version was imported or you are not sure, rotate credentials that were reachable from that environment. Milvus asks anyone whose logs show a connection to `131.162.125.176:8080` to treat that environment's credentials as compromised and contact security@zilliz.com.

## FAQ

**Which PyMilvus versions are malicious?**

pymilvus 3.0.6 on PyPI and 3.1.0rc122 on TestPyPI, plus source installs from the `master` branch between 07:06 and 07:25 UTC on 22 December 2026, according to the Milvus advisory. Other releases, the Milvus server and the Java, Go and Node.js SDKs are not affected, per the same advisory.

**Did the PyMilvus stealer actually steal anything?**

Milvus says it found no evidence of data being transmitted. Our isolated test of the collector function from the file matching the published indicator raised `ValueError` on every run, which stops the payload before its upload call. We did not inspect the deleted 3.0.6 wheel itself.

**Do I still need to rotate credentials if I imported 3.0.6?**

Milvus recommends it, and our test does not change that. The code read environment variables and credential files into memory before it failed, and the safe default for any environment that ran attacker code is rotation.

**Which version should I install now?**

Milvus recommends 3.0.7, uploaded to PyPI on 23 December 2026 and built from the 3.0 branch. We confirmed the 3.0.7 wheel on PyPI matches its published hashes and the `v3.0.7` git tag file for file.

**How did the attacker publish through Trusted Publishing?**

Trusted Publishing authenticates the GitHub workflow, not the person behind it. According to the CSA, the attacker used the `sre-ci-robot` account to push to `master` and create a release, which triggered the project's own publish workflow. Socket also traces the malicious commit to that account. How the account was compromised is not public as of 27 December 2026.

**Is the malicious code still on GitHub?**

Yes, as of 27 December 2026. It is not in `master`'s history and the `v3.0.6` tag is gone, but commit `89eb3cd` is still fetchable by its full SHA and `refs/pull/4035/head` contains the same file.

**Does langchain-milvus pull in PyMilvus 3.0.6?**

langchain-milvus 0.4.0 accepts `pymilvus>=3.0.0,<4.0`, so an unpinned install during the window could have resolved to 3.0.6. Since 3.0.6 was deleted from PyPI, new installs resolve to 3.0.7 or another available version.

**How do I check for PyMilvus 3.0.6 without triggering it?**

Use `python -m pip show pymilvus` for the version and `sha256sum` on the installed `pymilvus/__init__.py`, comparing against `4a15afd2e627763b22d9ccba980d8a48a32ed7169dad4df7148dab0f1e5b8bef`. Do not run `import pymilvus`.

*Sources: [Milvus security advisory](https://milvus.io/blog/pymilvus-3-0-6-security-advisory.md), [Socket: PyMilvus supply chain attack](https://socket.dev/blog/pymilvus-compromise), [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-pymilvus-release-pipeline-compromise-20261/), [LibSentra via DEV Community](https://dev.to/libsentra/two-aiml-sdks-compromised-in-72-hours-provenance-is-not-security-333g), [milvus-io/pymilvus on GitHub](https://github.com/milvus-io/pymilvus), [pymilvus on PyPI](https://pypi.org/project/pymilvus/)*
