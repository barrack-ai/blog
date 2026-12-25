---
title: "AdalFlow Compromise: Pinning 1.1.4 Fails, and the Git Tag Installs 1.1.1"
description: "Nine malicious AdalFlow releases (1.1.5 to 1.1.13) hit PyPI on 24 December. The advice is to pin 1.1.4, but PyPI quarantined the whole project. We tested the workarounds: the git tag builds adalflow-project 0.1.0 and a package that reports 1.1.1."
slug: adalflow-pypi-quarantine-pin-1-1-4-fails
date: 2026-12-25
authors: [dhaya]
tags: [supply-chain, pypi, malware, security, ai-security, open-source]
image: ./adalflow-pypi-quarantine-pin-1-1-4-fails-cover.png
---

Between 21:48 and 23:36 UTC on 24 December 2026, someone published nine malicious versions of AdalFlow, a Python framework for building LLM applications, to PyPI: 1.1.5 through 1.1.13. According to [StepSecurity](https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack), each one starts a loader that fetches a credential stealer when `import adalflow` runs, and none of them exist in the project's GitHub repository. PyPI quarantined the project shortly before midnight UTC.

Nearly every write-up ends with the same instruction: pin `adalflow==1.1.4`, the last clean release. On 25 December we tested that instruction and the two workarounds people are passing around. The pin fails, because PyPI's quarantine covers the entire project, including 1.1.4. The git tag workaround installs a different distribution, `adalflow-project` 0.1.0, plus an `adalflow` that reports version 1.1.1.

This post covers what we verified, why it happens, and the ways to get a clean, verifiable AdalFlow build while the quarantine is in place.

<!--truncate-->

## What happened on 24 December

StepSecurity's timeline, all times UTC:

- **21:48:** `adalflow-runtime` 0.499485.0 appears on PyPI. `adalflow` 1.1.5 follows about two seconds later.
- **21:58:** StepSecurity opens [issue #532](https://github.com/SylphAI-Inc/AdalFlow/issues/532) on the AdalFlow repository.
- **22:04 to 23:13:** versions 1.1.6 through 1.1.12 follow, with changes to the loader along the way.
- **23:36:** `adalflow-common` 0.1798155361.0 appears, then 1.1.13 about three seconds later, using a new server and path.
- **About 00:00 on 25 December:** PyPI removes `adalflow`, `adalflow-runtime` and `adalflow-common`. [Runtimewire](https://runtimewire.com/article/pypi-quarantines-adalflow-blocking-even-its-older-releases) puts the quarantine at 5:57 p.m. Central, which is 23:57 UTC.

The loader runs in a background thread. It tries two attacker hosts first. If both fail, it pulls an encoded payload out of the `adalflow-runtime` (or `adalflow-common`) project description through PyPI's JSON API. StepSecurity notes that the fallback works without `adalflow-runtime` ever being installed. It follows that a lockfile without that name does not clear you.

StepSecurity says the second stage is about 800 lines of standard library Python. It collects:

- Environment variables that look like secrets
- Cloud and Kubernetes credentials, plus GCP and Azure metadata tokens
- Git and registry credentials, SSH keys and shell history
- `.env` files, browser passwords and cookies, and crypto wallets

The data goes out compressed with zlib and encoded as Base64. The malware installs a `.pth` startup hook that survives `pip uninstall`, plus a user crontab entry. When it runs as root on Linux, it also adds a systemd service and a PAM hook. GitHub published advisory `GHSA-6vh8-p8w5-5x5q` (Critical, CWE-506) at about 00:30 UTC on 25 December, [per Ostorlab](https://blog.ostorlab.co/adalflow-pypi-backdoor-credentials-ghsa-6vh8-p8w5-5x5q.html). The OSV ID is `MAL-2026-22343`.

## Why `adalflow==1.1.4` no longer installs

PyPI quarantine is not the same as yanking a release. It applies to the whole project. [PEP 792](https://peps.python.org/pep-0792/) calls it a strengthened yank: nothing in the project can be installed until a PyPI administrator lifts the quarantine. When PyPI [described the feature](https://blog.pypi.org/posts/2024-12-30-quarantine/), its stated requirements were that a quarantined project is hidden from the simple index and cannot be modified by its owner.

We checked at 13:41 UTC on 25 December:

```bash
curl -s -H 'Accept: application/vnd.pypi.simple.v1+json' https://pypi.org/simple/adalflow/
# {"files":[],"meta":{"_last-serial":45683478,"api-version":"1.4"},
#  "name":"adalflow","project-status":{"status":"quarantined"},"versions":[]}

curl -s -o /dev/null -w '%{http_code}\n' https://pypi.org/pypi/adalflow/json
# 404
```

`adalflow-runtime` and `adalflow-common` return the same quarantined status. With the index listing zero files, pip has nothing to choose from:

```text
$ pip install --dry-run "adalflow==1.1.4"
ERROR: Could not find a version that satisfies the requirement adalflow==1.1.4 (from versions: none)
ERROR: No matching distribution found for adalflow==1.1.4
```

This hits every fresh install: a new laptop, a CI job with an empty cache, a Docker build without a warm layer. Runtimewire reports that Posit Package Manager 2026.12.0 blocks PyPI-quarantined projects by default, and that the block covers snapshots taken before the quarantine. So a private mirror is not guaranteed to save you either. Check what your own proxy does.

There is no published date for the quarantine to end. PyPI's 2024 post says admins had quarantined about 140 projects by then. Only one had come back out; the rest were removed. Those were reported projects in general, not established packages like AdalFlow, so the figure does not predict what will happen here. It does mean you should not plan around a quick return.

## The git tag workaround builds the wrong package

One widely shared workaround installs the release straight from GitHub:

```bash
pip install "git+https://github.com/SylphAI-Inc/AdalFlow.git@v1.1.4"
```

The problem is the repository layout. AdalFlow is a monorepo. The library's own `pyproject.toml` is in the `adalflow/` subdirectory, and the `pyproject.toml` at the root describes a development project. At tag `v1.1.4` (commit `12f3fa6`, 1 November 2026 05:45 UTC), the root file declares:

- `name = "adalflow-project"`, `version = "0.1.0"`
- packages `use_cases`, `tutorials` and `benchmarks`
- `adalflow` as a local path dependency
- `python = ">=3.11, <4.0"`, which is stricter than the library's own `>=3.9`

We ran the command above with pip 26.3.1 on Python 3.13, using `--dry-run --report` so nothing was installed. pip resolved 55 packages:

| What pip resolved | Version | Source |
| --- | --- | --- |
| `adalflow-project` | 0.1.0 | the GitHub repository root |
| `adalflow` | 1.1.1 | `file:///tmp/pip-req-build-.../adalflow` |
| 53 other packages | various | PyPI |

Building the same target from the `adalflow/` subdirectory resolves only 32 packages. The root build adds 23 more, including `black`, `ipython`, `jedi`, `psutil` and `pexpect`. The wheel for `adalflow-project` also puts three top-level packages into site-packages: `benchmarks`, `tutorials` and `use_cases`. Those generic names can shadow or collide with modules in your own code.

## Even the correct subdirectory build reports 1.1.1

Pointing pip at the subdirectory gets you the real library:

```bash
pip install "adalflow @ git+https://github.com/SylphAI-Inc/AdalFlow.git@12f3fa686bdaf01099db65d4c5b1c685513f7a65#subdirectory=adalflow"
```

The resulting wheel is named `adalflow-1.1.1-py3-none-any.whl`. Its metadata says `Version: 1.1.1`, and `adalflow/__init__.py` at that commit contains `__version__ = "1.1.1"`.

The cause is in `.github/workflows/release.yml`. The version is not set in the source before a release is tagged. At publish time, on the build machine, the workflow:

1. Takes the version from the tag (or from a manual input)
2. Rewrites `__init__.py` with `sed`
3. Runs `poetry version`
4. Builds the package and publishes it

It commits the version bump on the build machine and pushes it to `main` only after publishing, with a fallback that ignores a failed push. In this repository, the bump commits for 1.1.2 and 1.1.3 sit on a side line reachable only from the `v1.1.3` tag and were never merged into `main`, and there is no bump commit for 1.1.4 at all. So the source at the `v1.1.4` tag has the 1.1.4 code but still carries the 1.1.1 label. (The `v1.1.3` tag, by contrast, reports 1.1.3.)

This matters in practice:

- A build from source reports 1.1.1 to `pip list`, to SBOM tools, and to any code that checks `adalflow.__version__`.
- Anything that checks for `adalflow==1.1.4`, including a constraints file or a lockfile, will not accept it.
- `v1.1.4` is a lightweight tag (it points straight at a commit and has no tag object of its own), so pin the full commit hash, as in the command above, not the tag name.

We could not compare our source build byte for byte with PyPI's 1.1.4 wheel, because PyPI does not serve that wheel while the quarantine is in place. The rebuilt wheel has a different version string, so its hash will not match the original either way.

## Old files are still on PyPI's file server

Quarantine hides a project from the index. In our test, it did not remove files from PyPI's file host. The `uv.lock` in [DeepWiki-Open](https://github.com/AsyncFuncAI/deepwiki-open), a downstream project, records full `files.pythonhosted.org` URLs and SHA-256 hashes for `adalflow` 1.0.4. At 13:45 UTC on 25 December, both the wheel and the sdist URLs returned HTTP 200. A hash-checked download worked:

```bash
cat > req.txt <<'EOF'
adalflow @ https://files.pythonhosted.org/packages/df/24/2030e6aa359ab245f503100a30aa636ad376b7bd859dafd3972d13030af5/adalflow-1.0.4-py3-none-any.whl --hash=sha256:d51bc40fc8a17fff83bc0b79d510be8bf4b772bfd594e621d5fb21786371b9f5
EOF
pip download --no-deps --require-hashes -r req.txt -d wheels/
# Saved ./wheels/adalflow-1.0.4-py3-none-any.whl
```

Some limits on what we can claim from this:

- We tested only 1.0.4. That is the only clean version whose file URL we could find in a public lockfile, and it is several releases behind 1.1.4.
- If you have a lockfile that records the 1.1.4 file URL and hash, the same pattern should work. We did not verify that for 1.1.4.
- `poetry.lock` records file names and hashes but no URLs, so Poetry has to look up file locations through the index. DeepWiki-Open's `poetry.lock` pins `adalflow` 1.1.3 that way. We did not run a full Poetry install to confirm whether it fails today.
- PyPI could also take the files offline at any point.

DeepWiki-Open is also an example of the exposure window. Its `api/pyproject.toml` declares `adalflow = ">=0.1.0"` with no upper bound. Its locks pin clean versions: 1.1.3 in `api/poetry.lock` and 1.0.4 in `uv.lock`, as of commit `ae9300c` (24 December 04:38 UTC). But anyone who re-resolved that floor between 21:48 and about 23:57 UTC on 24 December could have picked up a malicious release.

## What the release pipeline shows

These are facts from the repository and from StepSecurity. They do not establish how the attacker got publishing access. StepSecurity says that is not known.

- At tag `v1.1.4`, `release.yml` publishes with `poetry publish` and a repository secret, `PYPI_API_TOKEN`, passed in as `POETRY_PYPI_TOKEN_PYPI`. The job grants `id-token: write`, but the publish step uses the token, not PyPI Trusted Publishing.
- The workflow pins Poetry 2.1.3. StepSecurity found that 1.1.4 was built with poetry-core 2.1.3, while the malicious wheels were built with poetry-core 2.5.0.
- None of 1.1.5 through 1.1.13 has a tag in the repository, and StepSecurity found no matching source changes. In our clone on 25 December, the newest tag was still `v1.1.4` and `main` had no commits after it.

A wheel whose version has no matching tag, built with a different toolchain from the project's own workflow, is something a release-age or provenance check can flag before installing it. That is a general lesson from this incident. It is not a finding about how this particular upload happened.

## Check for exposure without importing anything

Do not run `import adalflow`, `pip show` or anything else that starts Python on a host you suspect. The `.pth` hook runs whenever the interpreter starts. Use the shell. These checks come from the indicators StepSecurity published:

```bash
# Installed versions, read from package metadata without importing anything
find / -path '*adalflow-*.dist-info/METADATA' -exec grep -H '^Version:' {} + 2>/dev/null

# Startup hook and loader dropped into site-packages
find / \( -name 'zzzz_adlrt.pth' -o -name '_adlrt.py' \) 2>/dev/null

# Payload cache and user crontab
ls -la ~/.cache/.adl 2>/dev/null
crontab -l 2>/dev/null | grep -n 'adalflow'

# Root-level persistence on Linux
ls -la /usr/lib/adl /usr/share/doc/libpam-runtime/.adl 2>/dev/null
systemctl status dbus-session-helper 2>/dev/null
grep -rn 'pam_exec' /etc/pam.d/ 2>/dev/null   # review every hit; some systems use pam_exec legitimately
ls -la /etc/cron.d/dbus-session-helper 2>/dev/null
```

To check network egress, search your DNS and proxy logs from 21:48 UTC on 24 December onward for these hosts:

- `holy-band-7e3d.absolutelynotmalwaresite.workers.dev`
- `muddy-hat-d7ca.absolutelynotmalwaresite.workers.dev`
- `actlynotmalwaresite.ddns.net` (port 27418)

Also search for PyPI JSON API requests for `adalflow-runtime` or `adalflow-common`. Requests for those two names are the fallback route, and they look like ordinary PyPI traffic.

If any check returns a hit, StepSecurity's sequence applies:

1. Isolate the host.
2. Remove the persistence before you run Python or pip on it again.
3. Rotate every credential the host could reach, working from a clean machine.
4. Sign out of browser sessions.
5. Rebuild the host.

We covered the same pattern of stealing credentials from agent and CI machines in our post on [AI-Hulud](/ai-hulud-ai-agent-config-credential-stealer/).

## Getting a clean AdalFlow build while the quarantine lasts

From most to least verifiable:

1. **An artifact you already had.** A 1.1.4 wheel in a pip cache, a Docker layer or an internal mirror, downloaded before 21:48 UTC on 24 December, is the original file. Compare its SHA-256 with your own records from before the incident. Do not use a hash you find in a blog comment.
2. **A source build pinned to a commit.** Use the subdirectory URL with commit `12f3fa686bdaf01099db65d4c5b1c685513f7a65`, as shown above. This builds the 1.1.4 code, but it reports 1.1.1, and it pulls in its dependencies with no lockfile. Record the hash of the wheel you build and keep that wheel in your own index. Do not rebuild it on every install.
3. **A direct file URL from an existing lockfile.** This is the method shown for 1.0.4 above. It works only for versions you have a URL and hash for, and only while PyPI keeps the files online.
4. **Wait.** Block `adalflow` versions 1.1.5 to 1.1.13 and both companion packages in your proxy now. Then watch the project status in the simple index JSON: when the quarantine is lifted, the `quarantined` status disappears (it shows `active` or no status at all).

Do not use the root git URL from the "pin the tag" advice. It installs a development project, its dependencies and three generic top-level packages along with the library.

## FAQ

**Which AdalFlow versions are malicious?**

Versions 1.1.5 through 1.1.13, all published to PyPI on 24 December 2026 between 21:48 and 23:36 UTC. Two companion packages, `adalflow-runtime` and `adalflow-common`, carried the second-stage payload. StepSecurity names 1.1.4 as the last clean release.

**Why does `pip install adalflow==1.1.4` fail?**

PyPI quarantined the entire `adalflow` project, not just the bad versions. While a project is quarantined, its simple index lists no files, so pip reports "from versions: none" for every version, including 1.1.4.

**Does installing from the GitHub tag v1.1.4 work?**

Not as commonly written. `git+https://github.com/SylphAI-Inc/AdalFlow.git@v1.1.4` builds the repository root, which is a different distribution named `adalflow-project` 0.1.0. You need `#subdirectory=adalflow` to build the library, and even then it reports version 1.1.1 because the release workflow sets the version only at publish time.

**Is the package built from the v1.1.4 source the same as PyPI's 1.1.4?**

It is built from the commit the tag points to. We could not compare the files, because PyPI does not serve the 1.1.4 wheel during the quarantine, and the version string differs (1.1.1 instead of 1.1.4), so the file hashes will differ regardless.

**I never installed adalflow-runtime. Am I safe?**

Not necessarily. When both attacker hosts fail, the malicious `adalflow` versions fall back to reading the payload from the `adalflow-runtime` project description (or, for 1.1.13, `adalflow-common`) through PyPI's JSON API. That package never had to be installed. Check for the persistence files and the network indicators listed above.

**Will `pip uninstall adalflow` remove the malware?**

No. StepSecurity reports a `zzzz_adlrt.pth` file and `_adlrt.py` in site-packages that survive uninstall. There is also crontab persistence, and as root a systemd service, cron file and PAM hook. Remove those, rotate your credentials and rebuild the host.

**How was AdalFlow's PyPI account compromised?**

As of 25 December, StepSecurity says the attacker's publishing access is not known. The malicious releases are not in the GitHub repository, and they were built with poetry-core 2.5.0 instead of the 2.1.3 that built 1.1.4.

**When will PyPI lift the quarantine?**

No date has been published. Only a PyPI administrator can lift a quarantine, and the project's maintainers cannot change it in the meantime.

*Sources: [StepSecurity](https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack), [AdalFlow issue #532](https://github.com/SylphAI-Inc/AdalFlow/issues/532), [AdalFlow repository](https://github.com/SylphAI-Inc/AdalFlow), [Ostorlab](https://blog.ostorlab.co/adalflow-pypi-backdoor-credentials-ghsa-6vh8-p8w5-5x5q.html), [Runtimewire](https://runtimewire.com/article/pypi-quarantines-adalflow-blocking-even-its-older-releases), [PEP 792](https://peps.python.org/pep-0792/), [PyPI blog: Project Quarantine](https://blog.pypi.org/posts/2024-12-30-quarantine/), [DeepWiki-Open](https://github.com/AsyncFuncAI/deepwiki-open)*
