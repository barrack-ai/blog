---
title: "Fork PR Attack: Gemini CLI's Exploited Workflow Is Still Unchanged"
description: "Unmerged pull requests ran attacker code in Gemini CLI, Genesis and preview builds at Supabase, tRPC and others on 18 to 20 December 2026. We checked the repos on 22 December: Gemini CLI's workflow is unchanged, Genesis shipped a partial fix. Plus a scanner."
slug: fork-pr-attack-gemini-cli-workflow-unchanged
date: 2026-12-22
authors: [dhaya]
tags: [supply-chain, ci-cd, github, ai-coding-tools, open-source, vulnerability, devops, cybersecurity]
image: ./fork-pr-attack-gemini-cli-workflow-unchanged-cover.png
---

Between 18 and 20 December 2026, two throwaway GitHub accounts opened pull requests against open source projects and closed almost all of them within minutes. Nobody merged anything. The projects' own automation still ran the attacker's code: in GitHub Actions jobs holding secrets at Google's Gemini CLI and at Genesis, and in Vercel and Netlify preview builds at Supabase, tRPC, Material UI, Chakra UI, Excalidraw, nodejs.org and Strapi's documentation.

In Gemini CLI, the job that ran the code held the project's `GEMINI_API_KEY`. The attacker's script encrypted the key to an RSA key only the attacker holds and left it in an 812-byte public workflow artifact.

As of 22 December 2026 at 11:40 UTC, Gemini CLI's `chained_e2e.yml`, the workflow behind that exposure, was last changed on 12 May 2026, months before the attack. No workflow file in the repository has changed since the attack. Genesis merged a change on 21 December that adds a check before its exposed job runs, but the job still checks out fork code. We checked both repositories' git history directly, and we built a small scanner for the workflow pattern that was abused.

<!--truncate-->

## Timeline

| Date (2026, UTC) | Event |
| --- | --- |
| 12 May | Last change to Gemini CLI's `chained_e2e.yml` (commit 9fe86435) |
| 16 Nov | Netlify starts holding fork previews from outside contributors for approval by default |
| 2 Dec | GitHub starts blocking `pull_request_target` by default in public repositories |
| 18 Dec, 17:52 | Account `massimotest2028` opens its first pull request, against Gemini CLI (#30933) |
| 18 to 19 Dec | `massimotest2028` opens 20 pull requests against 11 repositories; code runs in 9 |
| 19 Dec, 13:10 to 13:25 | Four pull requests against Genesis; the last produces an 11.7 MB encrypted artifact |
| 20 Dec, 00:16 | nodejs.org publishes its incident report on the 19 December run |
| 20 Dec, 10:45 | Account `nespresso2020` is created |
| 20 Dec, 12:20 to 15:11 | `nespresso2020` opens 14 pull requests against 11 projects |
| 20 to 21 Dec | StepSecurity (20 Dec), SafeDep, OX Security and others publish analyses; The Hacker News reports (21 Dec) |
| 21 Dec, 22:55 | Genesis merges PR #4183, adding a check before its Nyx Plugin job |
| 22 Dec, 11:40 | Our check: Gemini CLI's workflow still unchanged since 12 May |

## How code ran without a merge

None of the pull requests needed approval from a maintainer to do damage. According to the published analyses, three routes worked.

**A `workflow_run` job that checks out fork code with secrets.** A first workflow runs on the pull request with no secrets. When it finishes, a second workflow, triggered by `workflow_run`, runs in the context of the main repository, where secrets are available. If that second workflow checks out the pull request's code and runs it, the fork's code runs with the secrets. This is what happened at Gemini CLI and Genesis.

**Preview builds that run the pull request's build commands.** Each pull request changed one line: a build or install command in `package.json`, `vercel.json` or `netlify.toml`. The hosting platform built a preview of the pull request, which ran the changed command. At Supabase, five pull requests arrived within an hour, each refining the payload, and the approval workflow ran only after the build had already executed, per The Hacker News.

**Install-time build backends.** At Genesis, the pull request swapped in a custom Python build backend in `pyproject.toml`. It ran during `uv pip install`, then deliberately failed so that a step marked `if: failure()` uploaded its output as an artifact.

## Gemini CLI: what ran and what has not changed

StepSecurity's reconstruction of the Gemini CLI attack:

- The pull requests changed the `test:always_passing_evals` script in `package.json` to run a file called `scripts/capture-secret.cjs`.
- The `Trigger E2E` workflow ran on the pull request and uploaded a small file naming the pull request's repository and commit.
- `chained_e2e.yml`, triggered by `workflow_run` when `Trigger E2E` completed, read that file and checked out the named repository and commit.
- Its `Evals (ALWAYS_PASSING)` job then ran the test script with `GEMINI_API_KEY` passed to the step.
- The output, encrypted to the attacker's RSA key, was uploaded as artifact `eval-logs-50371152609-1`, 812 bytes. StepSecurity said on 20 December that it was still listed and had not expired, with an expiry date of 25 December.

The Hacker News reported that the job log showed the key present and 39 characters long.

We checked the repository's history on 22 December. The latest commit on the main branch was 153967b3, dated 21 December 2026 at 20:12 UTC. `chained_e2e.yml` was last changed by commit 9fe86435 on 12 May 2026. It still checks out the repository and commit passed in from the triggering run, in four separate jobs, and passes `GEMINI_API_KEY` to steps in those jobs. No file under `.github/workflows` has changed since 18 December.

The Hacker News reported no statement from Google or the Gemini CLI maintainers. A researcher opened issue #30958 asking them to treat the key as compromised; according to the same report, the only response had come from a triage bot that failed. A changed workflow file is not the only possible fix: a key can be revoked, and settings outside the repository can change. Neither is visible from the repository, and we cannot confirm either way.

## Genesis: a partial fix on 21 December

At Genesis, the exposed workflow was `nyx_plugin.yml`, a `workflow_run` job that runs on a GPU runner. It checks out the pull request's repository at the pull request's commit, with `allow-unsafe-pr-checkout: true`, and also checks out a private plugin repository using the `GENESIS_REPO_CONTENTS_READ_ONLY_ACCESS_TOKEN` secret. The job only ran when the gate run's title started with "Ready" or the run was a re-run, and the attacker edited a pull request title to "Ready - chore: test metadata check".

The Hacker News reported that the payload collected environment variable names, token lengths, the private repository's file list, recent commits and configuration. Researchers said the private plugin's file list and configuration should be treated as disclosed.

PR #4183, merged on 21 December at 22:55 UTC, is titled "Verify Gate ran on a runner before starting Nyx Plugin workflow". Our reading of the diff:

- It adds a `verify-gate` job on an ordinary CPU runner that runs first.
- That job asks the GitHub API whether the gate workflow's `precommit-checks` job actually ran on a runner. If it did not, the GPU job does not start.
- A code comment explains the case being closed: a fork pull request with broken YAML in the gate workflow fails before the approval step, producing a completed gate run with zero jobs.
- It also requires the triggering run to have come from a `pull_request` event.

What did not change: the job still checks out the fork's code with `allow-unsafe-pr-checkout: true`, and the private repository token is still used in the same job. The updated code comment says external fork pull requests require maintainer approval under the repository's `all_external_contributors` policy before the gate can run, and that the new check enforces this.

## Preview builds and the platform defaults

For the preview-build route, the platforms already had protections, and the outcome depended on whether a project used them.

- **Vercel** offers Git Fork Protection, which holds deployments from fork pull requests until a team member approves. The Hacker News reported that svelte.dev had it on, so Vercel never built the attacker's pull request.
- **Netlify** has held fork previews from outside contributors for approval by default since 16 November 2026. That default does not override weaker options a project chose before then.
- **nodejs.org** found its preview had run the script and sent a 19 KB file, but held only values meant to be public. Matt Cowley, a member of the team, said "no secrets were exposed as a result of this attempted attack."
- **Mermaid's** Netlify preview built without sensitive variables, per The Hacker News.

OX Security reported that later payloads tried to read temporary AWS credentials from build-process memory and cloud metadata endpoints. Whether those reads worked is not public.

## Why GitHub's December change did not stop it

`pull_request_target` was the trigger most commonly abused in earlier attacks of this kind. GitHub has blocked it by default in public repositories since 2 December 2026. OX Security reported that the two first-wave attempts that relied on it never started.

The routes that worked avoided that trigger entirely. A `workflow_run` workflow can pull in fork code just as directly, and preview builds and package installers run outside GitHub Actions' trigger rules altogether. The Hacker News noted one exception still being examined: three `pull_request_target` workflows at cybersemics/em ran the fork script on 20 December with tokens present, and a quoting error stopped the upload. It is not yet known why the block did not apply there.

## What is still unknown

- Whether any secret was actually stolen. Every upload was encrypted to the attacker's key, so the contents cannot be checked from public data.
- Whether Google has revoked the Gemini CLI key, or changed settings outside the repository.
- Who operates the two accounts, and whether one operator is behind both. `massimotest2028` has been deleted, and both profiles now return 404.
- Which two first-wave repositories did not execute the code, and the full list of second-wave targets.
- Whether the AWS credential reads in preview builds succeeded.

## Check your own workflows

The script below reads every file in a repository's `.github/workflows` folder. It flags files triggered by `workflow_run` or `pull_request_target` that check out a `ref` or `repository` taken from an expression (such as the triggering run's commit, or an output passed in from another job), or that set `allow-unsafe-pr-checkout: true`. For each flagged file it lists the secrets the file references and any environments it uses. It uses only the Python standard library.

```python
#!/usr/bin/env python3
"""Flag GitHub Actions workflows that may run fork pull request code with secrets.

Usage: python3 check_fork_workflows.py path/to/repo [more repos...]
Reads .github/workflows/*.yml and *.yaml. Standard library only. Output is a
list of files to review by hand, not a verdict.
"""
import os, re, sys

CHECKOUT = re.compile(r'uses:\s*[\'"]?actions/checkout@')
TRUSTED = re.compile(r'^\$\{\{\s*(github\.sha|github\.ref|github\.ref_name|github\.repository|job\.workflow_sha|job\.workflow_repository)\s*\}\}$')

def checkout_inputs(lines, i):
    """Collect ref/repository values from the 'with:' block under a checkout step."""
    indent = len(lines[i]) - len(lines[i].lstrip())
    found = {}
    for line in lines[i + 1:i + 25]:
        stripped = line.strip()
        cur = len(line) - len(line.lstrip())
        if stripped.startswith('- ') and cur <= indent:
            break  # next step
        m = re.match(r'(ref|repository|allow-unsafe-pr-checkout)\s*:\s*(.+)', stripped)
        if m:
            found[m.group(1)] = m.group(2).strip().strip('\'"')
    return found

def trigger_block(lines):
    """Return the workflow's top-level 'on:' block, without comments."""
    out, inside = [], False
    for line in lines:
        code = line.split('#', 1)[0].rstrip()
        if re.match(r'^[\'"]?on[\'"]?\s*:', code):
            inside = True
            out.append(code)
            continue
        if inside:
            if code and not code[0].isspace():
                break  # next top-level key
            out.append(code)
    return '\n'.join(out)

def scan(path):
    text = open(path, encoding='utf-8', errors='ignore').read()
    lines = text.splitlines()
    on_block = trigger_block(lines)
    triggers = [t for t in ('workflow_run', 'pull_request_target') if re.search(rf'\b{t}\b', on_block)]
    uses_secrets = sorted(set(re.findall(r'secrets\.([A-Za-z0-9_]+)', text)) - {'GITHUB_TOKEN'})
    environments = sorted(set(m.strip('\'"') for m in re.findall(r'^\s*environment:\s*(\S+)', text, re.M)))
    notes = []
    for i, line in enumerate(lines):
        if not CHECKOUT.search(line):
            continue
        inputs = checkout_inputs(lines, i)
        if inputs.get('allow-unsafe-pr-checkout', '').lower() == 'true':
            notes.append(f'line {i + 1}: checkout sets allow-unsafe-pr-checkout: true')
        for key in ('ref', 'repository'):
            val = inputs.get(key)
            if val and '${{' in val and not TRUSTED.match(val):
                notes.append(f'line {i + 1}: checkout {key} comes from {val}')
    if triggers and notes:
        print(f'REVIEW {path}')
        print(f'    trigger: {", ".join(triggers)}')
        for n in notes:
            print(f'    {n}')
        print(f'    secrets referenced in file: {", ".join(uses_secrets) or "none besides GITHUB_TOKEN"}')
        if environments:
            print(f'    environments used: {", ".join(environments)} (check whether they require a reviewer)')
        return 1
    return 0

flagged = total = 0
for repo in sys.argv[1:] or ['.']:
    wf = os.path.join(repo, '.github', 'workflows')
    if not os.path.isdir(wf):
        print(f'no workflows folder in {repo}')
        continue
    for f in sorted(os.listdir(wf)):
        if f.endswith(('.yml', '.yaml')):
            total += 1
            flagged += scan(os.path.join(wf, f))
print(f'{total} workflow files checked, {flagged} to review')
```

Run it from the root of a repository:

```bash
python3 check_fork_workflows.py .
```

We tested it on both affected repositories as of 22 December. On Gemini CLI it flagged 2 of 47 workflow files: `chained_e2e.yml`, and a `pull_request_target` workflow whose job runs in a deployment environment, which can require a reviewer (the script reports the environment so you can check). On Genesis it flagged 1 of 8: `nyx_plugin.yml`.

So treat each result as a file to read, not a finding. The script does not understand job-level `if:` conditions, environment protection rules, or which step actually receives a secret, and it does not check preview platforms or package install scripts at all.

## What to do now

Steps 1 and 3 to 6 come from StepSecurity's recommendations and The Hacker News's summary of the researchers' advice. Step 2 combines StepSecurity's advice with our own suggestion, marked below.

1. **Rotate every secret a fork build could read.** That includes preview-environment variables, Vercel and Netlify tokens, cloud roles a preview build can reach, and any secret passed to a `workflow_run` job that runs fork code.
2. **Do not run fork code in a job that holds secrets.** Build and test fork pull requests with the `pull_request` trigger, which gets no secrets. If a privileged job is truly needed, StepSecurity's advice is to have a maintainer approve the exact commit first. Our suggestion on top: a deployment environment with required reviewers adds a manual stop, but it does not by itself pin the commit that runs.
3. **In `workflow_run` jobs, do not check out the triggering run's head.** Do not trust repository names or commit hashes read from artifacts uploaded by the untrusted run.
4. **Lock preview builds.** Turn on Vercel's Git Fork Protection, review Netlify's setting for untrusted deploys instead of assuming the new default applies, and set build and install commands in the platform's project settings rather than reading them from the pull request.
5. **Clean up.** Search failed deployments and job logs for the script names `capture-secret.cjs`, `cache-write-proof.cjs`, `_env_check.cjs`, `_build_backend.py` and `site_check.mjs`. Delete artifacts and caches those runs produced.
6. **Watch outbound traffic from build hosts.** Uploads went to `ntfy[.]sh` topics in the first wave and `webhook[.]site` URLs in the second.

## FAQ

**What happened to Gemini CLI's GitHub Actions?**

An unmerged pull request changed a test script. A `workflow_run` workflow, `chained_e2e.yml`, checked out the pull request's code and ran it with `GEMINI_API_KEY` available. The script uploaded the key, encrypted to the attacker's key, as a public 812-byte artifact.

**Has Gemini CLI fixed the workflow?**

Not in the repository as of 22 December 2026 at 11:40 UTC. `chained_e2e.yml` was last changed on 12 May 2026. Whether the key has been revoked is not public.

**How can a pull request run code without being merged?**

Through automation that builds or tests the pull request: `workflow_run` jobs that check out its code, preview deployments that run its build commands, and install steps that run its build backend.

**Why didn't GitHub's pull_request_target block stop it?**

The successful routes did not use `pull_request_target`. They used `workflow_run`, preview platforms and package installers, which the block does not cover.

**Which projects were affected?**

Code ran in Gemini CLI and Genesis GitHub Actions jobs, and in Vercel or Netlify previews at Supabase, Excalidraw, tRPC, Material UI, Chakra UI, nodejs.org and Strapi's documentation. Genesis, tRPC and Chakra UI were also targeted in the second wave.

**Were secrets stolen?**

Not confirmed. Every upload was encrypted to the attacker's key. nodejs.org said its preview held only public values.

**What did Genesis change?**

On 21 December it added a job that confirms the approval-gated gate workflow actually ran on a runner before its GPU job starts. The GPU job still checks out fork code.

**How do I check my own repository?**

Run the script in this post against your repository, then read each flagged workflow by hand. Also check your Vercel and Netlify fork settings.

*Sources: [StepSecurity reconstruction](https://www.stepsecurity.io/blog/massimotest2028-pull-request-ci-attack), [The Hacker News report](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html), [OpenSourceMalware on the preview builds](https://opensourcemalware.com/blog/github-attack-google-supabase), [Threadlinqs summary](https://intel.threadlinqs.com/threat/TL-2026-8904), [QUE.com on the second wave](https://que.com/the-fork-pull-request-attack-came-back-sunday-gemini-clis-stolen-key-is-still-in-a-public-artifact/), [Gemini CLI repository](https://github.com/google-gemini/gemini-cli), [Genesis repository](https://github.com/Genesis-Embodied-AI/genesis-world)*
