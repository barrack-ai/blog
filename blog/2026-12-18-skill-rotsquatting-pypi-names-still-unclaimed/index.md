---
title: "Skill Rotsquatting: 956 PyPI Names Bloom Flagged Are Still Unclaimed"
description: "Bloom Security found AI agent skills telling agents to install packages nobody owns. It locked 696 npm names but could not hold PyPI names. On 18 December 2026, 956 of the 960 PyPI names it listed were still unregistered. A checker for your own skills."
slug: skill-rotsquatting-pypi-names-still-unclaimed
date: 2026-12-18
authors: [dhaya]
tags: [ai-security, supply-chain, ai-coding-tools, open-source, github, threat-intelligence, cybersecurity]
image: ./skill-rotsquatting-pypi-names-still-unclaimed-cover.png
---

On 15 December 2026, Bloom Security published research it calls Project Dibs. It describes skill rotsquatting: an AI agent skill tells the agent to install a package, clone a repository or fetch a domain, and that name no longer has an owner, or never had one. Anyone can register it. The next agent that follows the skill runs whatever the new owner put there, with the user's permissions.

Bloom registered some of those names itself and published inert placeholders. It reports more than 200,000 downloads of those placeholders in the first 48 hours, and press reports say the downloaders included agents at Fortune 500 companies. It also published a list of flagged references on GitHub.

Bloom could only hold names on registries whose rules allowed it: npm, Docker Hub and crates.io, according to the Cloud Security Alliance's summary of the research. PyPI was not one of them. We took Bloom's published list and checked every Python package name it marks as registerable against PyPI at 14:46 UTC on 18 December 2026. Of 960 distinct names, 956 still do not exist on PyPI. Skills that reference them are still on GitHub, including in repositories with tens of thousands of stars.

<!--truncate-->

## Timeline

| Date (2026) | Event |
| --- | --- |
| 13 to 14 Dec | 696 npm packages created under one account, each described as a Bloom Security placeholder for Project Dibs (npm registry data) |
| 15 Dec | Bloom publishes its skill rotsquatting research |
| 17 Dec | The Hacker News reports the findings; Bloom's GitHub dataset gets its latest commit at 14:55 UTC |
| 18 Dec, 14:46 UTC | Our check: 956 of 960 registerable PyPI names in the dataset return no project on PyPI |

## What skill rotsquatting is

A skill is a folder of instructions, usually a `SKILL.md` file plus scripts, that an agent such as Claude Code loads to do a task. Many skills include setup lines such as `pip install <tool>`, `npx <server>` or `git clone github.com/<owner>/<repo>`. The agent reads the line and runs it.

A reference rots when the thing it names goes away. Bloom groups the causes into a few kinds, as summarised by the Cloud Security Alliance:

- **Vanished:** the package, repository or account was deleted, renamed or transferred. Bloom found 337 skills that depend on one deleted GitHub account.
- **Misplaced:** an internal package name that only exists on a private registry, which a public registry will resolve if someone claims it there.
- **AI slop:** a name that never existed, written into a skill and never tested. Bloom cites 64 unpublished npm names that start with `ai-`.
- **Local:** a bare `pip install <name>` where the name is the skill author's own local project, so the public registry answers instead.

Bloom contrasts this with slopsquatting, where an attacker bets on names a model might hallucinate in the future. Here the names are already written into published skills, so an attacker does not have to guess which name agents will ask for.

## What Bloom measured

The Cloud Security Alliance's research note gives the census figures from Bloom's write-up. Bloom found 1,093,159 skills in 65,279 GitHub repositories (repositories with at least 10 stars, pushed since October 2025). It also scanned five public skill marketplaces and aggregators: LobeHub, skills.sh, agentskill.sh, claudemarketplaces.com and SkillsMP.

In the marketplaces alone it counted 3,749 dangling references in 3,526 skills. Across the whole census, it says 2,692 names referenced by 5,183 skills were free for anyone to register, and 10,185 skills had at least one rotted reference. Registerable names appeared in 56 GitHub repositories with more than 1,000 stars and 11 with more than 10,000.

The dataset Bloom published on GitHub uses different totals: 11,830 flagged references across 9,432 skills, pointing to 5,328 names. It marks each reference as one of three statuses:

| Status in Bloom's dataset | References |
| --- | --- |
| Registerable (anyone can claim the name now) | 3,816 |
| Owner-controlled (the project owner holds the parent namespace) | 6,492 |
| Protected by Bloom (Bloom claimed the name defensively) | 1,522 |

The Cloud Security Alliance notes that Bloom has not explained the difference between the blog figures and the GitHub figures. We use the GitHub dataset below because it is the one anyone can download and check.

## Bloom could not lock the PyPI names

Bloom's placeholders exist only where the registry allowed it. The Cloud Security Alliance names npm, Docker Hub and crates.io as the places it could hold names. On PyPI, RubyGems and GitHub, the note says, registry policy stopped Bloom from holding them.

The dataset shows the result. Every npm reference is either owner-controlled or protected by Bloom. None is marked registerable. For PyPI, the picture is the reverse: no PyPI name is marked as protected, and 1,669 PyPI references are marked registerable. Those 1,669 references cover 960 distinct names and 1,445 skill entries.

We checked the npm side first. All 696 npm names marked as protected by Bloom exist on the registry. They were created on 13 December (548 names) and 14 December (148 names), all by one maintainer account, and each carries the description "Security placeholder reserved by Bloom Security as part of Project Dibs."

## What we found on PyPI on 18 December

We queried PyPI's JSON API for each of the 960 registerable names at 14:46 UTC on 18 December 2026, three days after Bloom's disclosure.

- **956 names** returned no project. They are referenced by 1,665 references in 1,442 skill entries in Bloom's dataset.
- **4 names** now exist. Two, `compas-rhino` and `compas-ghpython`, list the COMPAS Association as author, and their earliest files on PyPI are dated 10 December 2026. The other two have earliest files dated 15 December 2026. We did not analyse the code in any of the four.

Most of the registerable PyPI references come from GitHub (1,321 of 1,669), followed by LobeHub (313), skills.sh (19), agentskill.sh (15, labelled agentskills.sh in the dataset) and SkillsMP (1).

We are not printing the 956 names. Bloom's dataset is public, so the list is not secret, but a blog post that repeats it adds nothing for defenders that the checker further down does not.

## The popular repositories still carry the references

A name only matters if a skill still points at it. We cloned four of the most-starred repositories that have registerable PyPI names in Bloom's dataset and searched their current default branch for each flagged name.

| Repository | Stars (per Bloom's dataset) | Registerable PyPI names | Still in the repo's Markdown files | Latest commit |
| --- | --- | --- | --- | --- |
| HKUDS/CLI-Anything | 58,758 | 17 | 17 | 22 Sep 2026 |
| sickn33/agentic-awesome-skills | 49,753 | 3 | 3 | 18 Dec 2026 |
| zhaoxuya520/reverse-skill | 44,683 | 1 | 1 | 14 Nov 2026 |
| mukul975/Anthropic-Cybersecurity-Skills | 36,191 | 13 | 11 | 10 Dec 2026 |

Of the 34 names, 32 still appear in the repositories' Markdown files, and all 34 were missing from PyPI in our check. Despite its name, `mukul975/Anthropic-Cybersecurity-Skills` is a community repository. It is not published by Anthropic.

For comparison, Anthropic's own repository of example skills, `anthropics/skills`, has no entries in Bloom's dataset. Our checker flagged only one name in it, `requires-python`, which is a project setting rather than a package.

## The @anthropic npm scope that Anthropic does not own

One finding in Bloom's write-up concerns Anthropic's name directly. According to the Cloud Security Alliance's summary, 549 skills reference packages under the npm scope `@anthropic/`, and none of those packages exist. Anthropic publishes under `@anthropic-ai/`. Bloom found that an unrelated npm account controls the `@anthropic/` scope, and it reports no malicious activity by that account.

The registry data matches. `@anthropic/claude-code` returns not found, while `@anthropic-ai/claude-code` exists. An npm user named `anthropic` maintains four packages from the json-schema-form project, the oldest created in January 2015. Bloom's dataset lists 712 references to 84 different `@anthropic/` package names, all marked owner-controlled. Bloom's README defines that status as a namespace held by the project owner, which does not describe these rows: the holder is not Anthropic.

For anyone writing skills, the practical point is simple: a skill that tells an agent to run `npx @anthropic/<anything>` does not install an Anthropic package. It fails today, and it would install whatever that account chose to publish if it ever published one.

## What the 200,000 downloads do and do not show

Bloom reports more than 200,000 downloads of its placeholders in the first 48 hours. The Cloud Security Alliance adds three caveats. The figure counts how often the names were fetched, which says nothing about damage. Mirrors, security scanners and CI caches can all add to it. And Bloom has not explained how it attributed traffic to agents at enterprises.

As of 18 December 2026, nobody has reported a real attack through a rotted skill reference, a CVE for it, or a threat actor using it. The figures come from Bloom's own census, telemetry and placeholder experiment, and Bloom is a commercial security vendor.

Bloom's telemetry also gives a sense of how often agents install things. It reports that agents average about 70 installs a month (about 350 on developer workstations), and that roughly one install attempt in 17 (about 6%) asks for a package that is missing from its registry.

## What is still unknown

- How many distinct organisations ran Bloom's placeholders. Bloom has said multiple enterprises did; the Fortune 500 detail comes from press reports, and no number has been given.
- Whether any attacker has registered a name from the list. A name that now exists on PyPI could belong to the original project, a researcher or someone else. Telling them apart requires looking at each package.
- Whether PyPI, GitHub or the skill marketplaces will block or reserve the flagged names.
- Why Bloom's blog figures and its GitHub dataset differ.

## Check your own skills

The script below reads install commands from code blocks in `.md` files, and from `.sh` and `.txt` files, under the folders you give it. It checks each `pip install`, `uv pip install`, `pipx install`, `uvx`, `npx`, `bunx`, `pnpm dlx` and `npm install -g` name against PyPI or npm and prints the ones that do not exist. It uses only the Python standard library and makes one request per unique name.

```python
#!/usr/bin/env python3
"""Flag package names in agent skill files that do not exist on PyPI or npm.

Usage: python3 check_skill_refs.py ~/.claude/skills ./.claude/skills
Reads install commands in code blocks of .md files, and in .sh/.txt files, under each path.
Standard library only. Makes one HTTPS request per unique name.
"""
import os, re, sys, urllib.request, urllib.error

PY = re.compile(r'\b(?:pip3?|uv pip|pipx)\s+install\s+([^\n`|;&]+)')
PY_RUN = re.compile(r'\buvx\s+([^\n`|;&]+)')
NPM = re.compile(r'\b(?:npx|bunx|pnpm dlx)\s+([^\n`|;&]+)')
NPM_G = re.compile(r'\bnpm\s+(?:i|install)\s+(?:-g|--global)\s+([^\n`|;&]+)')
FILES = ('.md', '.sh', '.txt')

def names(args, skip_after_flag=()):
    out = []
    toks = args.split('#')[0].split()  # drop trailing shell comments
    i = 0
    while i < len(toks):
        t = toks[i].strip('"\'')
        if t.startswith('-'):
            if t in skip_after_flag:
                i += 1  # flag takes a value, e.g. -r requirements.txt
            i += 1
            continue
        if (t.startswith(('.', '/', '~', '$', '<', '{', 'git+', 'http'))
                or ('/' in t and not t.startswith('@'))
                or re.search(r'\.(py|txt|toml|cfg|whl|gz|zip|js|json)$', t)):
            i += 1
            continue
        out.append(t)
        i += 1
    return out

def py_name(t):
    return re.split(r'[\[<>=!~;@ ]', t, maxsplit=1)[0]

def npm_name(t):
    if t.startswith('@'):
        parts = t.split('@')
        return '@' + parts[1] if len(parts) > 1 else t
    return t.split('@')[0]

def exists(url):
    try:
        urllib.request.urlopen(url, timeout=20)
        return True
    except urllib.error.HTTPError as e:
        return False if e.code == 404 else None
    except Exception:
        return None

refs = {}  # (registry, name) -> set of files
for root in sys.argv[1:] or ['.']:
    for d, _, fs in os.walk(os.path.expanduser(root)):
        for f in fs:
            if not f.endswith(FILES):
                continue
            p = os.path.join(d, f)
            try:
                text = open(p, encoding='utf-8', errors='ignore').read()
            except OSError:
                continue
            if f.endswith('.md'):  # only commands inside code blocks or `inline code`
                text = '\n'.join(re.findall(r'```[^\n]*\n(.*?)```', text, re.S) +
                                 re.findall(r'`([^`\n]+)`', text))
            for m in PY.finditer(text):
                for t in names(m.group(1), ('-r', '-c', '-e', '--requirement', '--index-url', '-i')):
                    refs.setdefault(('pypi', py_name(t).lower()), set()).add(p)
            for m in PY_RUN.finditer(text):
                for t in names(m.group(1), ('--with', '--python'))[:1]:
                    refs.setdefault(('pypi', py_name(t).lower()), set()).add(p)
            for m in list(NPM.finditer(text)) + list(NPM_G.finditer(text)):
                for t in names(m.group(1))[:1 if m.re is NPM else None]:
                    refs.setdefault(('npm', npm_name(t)), set()).add(p)

missing = 0
for (reg, n), files in sorted(refs.items()):
    if not re.fullmatch(r'@?[A-Za-z0-9][A-Za-z0-9._/-]*[A-Za-z0-9]', n):
        continue
    url = (f'https://pypi.org/pypi/{n}/json' if reg == 'pypi'
           else 'https://registry.npmjs.org/' + n.replace('/', '%2f'))
    ok = exists(url)
    if ok is False:
        missing += 1
        print(f'NOT ON {reg.upper()}: {n}')
        for p in sorted(files):
            print(f'    {p}')
    elif ok is None:
        print(f'could not check {reg}:{n}')
print(f'{len(refs)} names checked, {missing} not found on their registry')
```

Run it against the places your agents load skills from. For Claude Code that is `~/.claude/skills` for personal skills and `.claude/skills` inside a project. Add any plugin or marketplace folders you use.

```bash
python3 check_skill_refs.py ~/.claude/skills ./.claude/skills
```

We tested it on `HKUDS/CLI-Anything`. It flagged all 17 PyPI names Bloom lists for that repository. It also flagged four more names that are not on PyPI and one that is not on npm, which shows why the output needs a human look.

Treat every line of output as something to review, not a verdict. A missing name can be a placeholder in an example, the author's own local project, or a tool meant to be installed another way. The script also has two blind spots. It only finds names that do not exist, so it will not catch a name that exists but changed hands. And it does not check GitHub repositories, Docker images or domains, which together make up most of the references in Bloom's dataset. For those, compare your skills against Bloom's published CSV.

## What to do now

1. **Inventory what your skills install.** Run the checker above, and search your skill folders for `git clone`, `docker pull` and URLs as well. Do the same for `AGENTS.md`, `CLAUDE.md` and editor rule files, which Bloom covers in a companion dataset of 276 flagged references.
2. **Compare against Bloom's list.** Download `affected-skills.csv` from the `bloom-security/project-dibs` repository and search it for the repositories and skills you use.
3. **Remove or fix rotted lines.** If you maintain a skill, test every install command on a clean machine. Point to the exact package that exists today, or remove the line.
4. **Pin what you install.** Use exact versions for packages, commit hashes for repositories and digests for images, so a name that changes hands does not silently change what runs.
5. **Route agent installs through a registry you control.** A private mirror or package proxy that only serves approved packages stops an agent from pulling a newly registered name from the public registry.
6. **Keep the permission prompt on.** An agent that asks before running `pip install` gives a person a chance to notice an unfamiliar name. Bloom's separate Atlas 2026 report, based on its own customers' endpoints, found permission prompts turned off in about 1 in 5 agent sessions.

If you write or review skills that call AI coding agents, two earlier posts here cover related attacks: [AI Hulud](/ai-hulud-ai-agent-config-credential-stealer/), where stolen GitHub tokens were used to plant agent config files, and [PromptMink](/promptmink-north-korea-claude-npm-malware/), where npm packages were built to be picked by coding agents.

## FAQ

**What is skill rotsquatting?**

It is Bloom Security's name for claiming a package, repository, image or domain that an AI agent skill still tells agents to install, after the original name was deleted, renamed or expired, or when it never existed. Whoever registers the name controls what the agent runs.

**How is skill rotsquatting different from slopsquatting?**

Slopsquatting bets on names a model might hallucinate in the future. Rotsquatting targets names that are already written into published skills, so the attacker knows in advance which name agents will request.

**Has anyone been attacked through skill rotsquatting?**

As of 18 December 2026, nobody has reported a real attack, a CVE or a threat actor tied to the technique. Bloom's 200,000 downloads came from its own inert placeholders.

**Why are the PyPI names still unclaimed?**

Bloom registered names only where registry rules allowed it: npm, Docker Hub and crates.io. The Cloud Security Alliance says registry policy on PyPI, RubyGems and GitHub stopped it. In our check on 18 December 2026, 956 of the 960 PyPI names marked registerable in Bloom's dataset still did not exist on PyPI.

**Are Anthropic's official skills affected?**

Anthropic's `anthropics/skills` repository has no entries in Bloom's dataset, and our checker flagged only a false positive in it. Separately, 549 skills reference an `@anthropic/` npm scope that Anthropic does not own; Anthropic publishes under `@anthropic-ai/`.

**Which skill marketplaces did Bloom scan?**

LobeHub, skills.sh, agentskill.sh, claudemarketplaces.com and SkillsMP, plus GitHub repositories with at least 10 stars pushed since October 2025.

**How do I check my own Claude Code skills?**

Run the script in this post against `~/.claude/skills` and your project's `.claude/skills` folder, then search Bloom's `affected-skills.csv` for the repositories you use. Review each flagged name by hand.

**Does pinning versions stop rotsquatting?**

Pinning stops a name from silently changing what it delivers, which covers names that change hands after you pin. It does not help if the name you pin was never the right package. Testing every install line on a clean machine catches that case.

*Sources: [Bloom Security Project Dibs dataset (GitHub)](https://github.com/bloom-security/project-dibs), [Cloud Security Alliance research note on skill rotsquatting](https://labs.cloudsecurityalliance.org/research/csa-research-note-skill-rotsquatting-agent-supply-chain-2026/), [Cloud Security Alliance Frontier Ready Digest, 17 Dec 2026](https://labs.cloudsecurityalliance.org/research/frontier-ready-digest-20261217/), [PyPI JSON API](https://pypi.org/), [npm registry](https://registry.npmjs.org/)*
