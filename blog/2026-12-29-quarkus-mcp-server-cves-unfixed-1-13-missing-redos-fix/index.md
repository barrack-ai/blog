---
title: "Quarkus MCP Server CVEs: Two Unfixed, and the 1.13 Line Never Got the ReDoS Patch"
description: "Red Hat published CVE-2026-157949 (6.5) and CVE-2026-157950 (8.8) against the Quarkus MCP Server on 22 and 24 December 2026. As of 29 December no upstream fix exists, the GitHub advisories list no affected package, and the 1.13.x line, which Apicurio Registry 3.4.1 pins, lacks the CVE-2026-149279 fix."
slug: quarkus-mcp-server-cves-unfixed-1-13-missing-redos-fix
date: 2026-12-29
authors: [dhaya]
tags: [ai-security, vulnerabilities, mcp, open-source, ai-tools, security]
image: ./quarkus-mcp-server-cves-unfixed-1-13-missing-redos-fix-cover.png
---

Red Hat published two CVEs against the Quarkus MCP Server extension in the week before Christmas. CVE-2026-157949 (CVSS 6.5) went public on 22 December 2026 and lets one client answer a server-initiated request meant for another client. CVE-2026-157950 (CVSS 8.8) followed on 24 December: notification connections in the stateless protocol get sequential IDs, so an authenticated user can guess them and take over another user's stream. A third report, for the WebSocket transport, has a Red Hat Bugzilla entry under CVE-2026-157951 but no published CVE record.

The Quarkus MCP Server is the Quarkiverse extension that Java teams use to expose tools, resources and prompts to AI agents over the Model Context Protocol. We checked the upstream repository, the GitHub Advisory Database and the CVE List directly on 29 December 2026. As of that date, no upstream commit or release addresses either of the two new CVEs, and their GitHub advisory records list no affected package. Earlier in December, the fix for a separate ReDoS flaw, CVE-2026-149279, reached four release lines but not 1.13.x. Apicurio Registry pins 1.13.2 in its newest version, 3.4.1.

<!--truncate-->

## The four December issues

Red Hat assigned all four IDs. In each published CVE record, the structured affected fields name a single product, the Red Hat build of Apicurio Registry 3, plus a package name. None of them gives Maven coordinates or a version range. Only the CVE-2026-149279 description mentions `io.quarkiverse.mcp:quarkus-mcp-server-core`, in free text.

| CVE | CVSS 3.1 | Issue | Upstream fix (29 Dec) |
| --- | --- | --- | --- |
| CVE-2026-149279 | 5.3 | ReDoS in resource template URIs | Yes, 10 Dec (not 1.13.x) |
| CVE-2026-157949 | 6.5 | Cross-connection response forgery | None |
| CVE-2026-157950 | 8.8 | Guessable transient connection IDs | None |
| CVE-2026-157951 | Not scored | WebSocket has no Origin check | None |

**CVE-2026-157950** (CWE-340, Red Hat rating Important) affects `quarkus-mcp-server-http`. Red Hat's description says transient notification connections get predictable sequential identifiers and their ownership is never checked. An authenticated attacker can intercept, modify or terminate notification streams that belong to other users. Erhan ERDOGAN reported it to Red Hat on 17 December. Red Hat labels the 8.8 score preliminary.

**CVE-2026-157949** (CWE-346, Red Hat rating Moderate) affects `quarkus-mcp-server-core`. When the server sends a request to a client, such as a sampling, elicitation or roots request, it waits for a response with a matching ID. The CVE record says a different client can send a crafted response with a predicted ID, and the server will use it as the real answer. The CVSS vector requires user interaction. Ugur Celik reported it on 17 December.

**CVE-2026-157951** is Red Hat Bugzilla 2605088, opened 22 December with severity high. It says the WebSocket endpoint, `/mcp/ws` by default, does not validate the `Origin` or `Host` header during the upgrade handshake. A malicious web page could therefore connect to a server on the victim's machine and call its tools. As of 29 December the bug is in status NEW with no fixed version. We found no record for this ID in the CVE List.

**CVE-2026-149279** is the earlier, fixed one. Each variable in a resource template URI was turned into an unanchored `([^/]+)` regex group, and some templates made matching slow enough to stall a thread. Taihei Shimamine reported it through the Quarkus team. Red Hat's Bugzilla lists affected versions as 1.0.0.Alpha3 through 3.0.0.Alpha1.

## What the code shows on 29 December

We cloned `quarkiverse/quarkus-mcp-server` and checked every current release line. The `main` branch head is commit `097e462`, dated 21 December 2026. None of the commits made on `main` or the release branches since 17 December mentions these CVEs. None changes the ID generation, the connection lookups or the WebSocket handshake code described below.

**Transient connection IDs.** In `ConnectionManager.java`, a normal session ID is built from a random UUID. A transient connection ID is the string `transient/` followed by a static counter that goes up by one each time. Transient connections are created for stateless requests, such as those from clients that speak protocol version `2026-07-28` or later. When such a client opens a `subscriptions/listen` stream, the server registers the transient connection under that counter-based ID so notifications can find it.

The HTTP transport looks up connections by the `Mcp-Session-Id` header. In the handlers we read for `DELETE` (session termination) and `GET` (the additional SSE stream), the server fetches whichever connection matches the header and acts on it. We found no check in those handlers that the caller opened that connection. That is the pattern Red Hat describes.

The counter scheme first appears in commit `93722dbe` on 16 June 2026. It is present in tags 2.0.0 through 3.0.0.Beta1 and absent from every 1.x tag we checked.

**Server request IDs.** `ServerRequests.java` keeps one map of pending server-to-client requests for the whole server, keyed by an ID from a singleton counter. When a response arrives, the handler is looked up by ID alone. The 1.13.x line uses the same `ServerRequests` class. Releases 1.10.x through 1.12.x use an equivalent class named `ResponseHandlers`. This map keyed by a sequential ID is present in every tag we checked, from 1.10.9 to 3.0.0.Beta1.

**WebSocket origin handling.** The WebSocket transport was added in October 2025. Its runtime code contains no reference to an `Origin` header in any tag we checked. The project's own security reference has said since July 2026 that the DNS rebinding check covers only the Streamable HTTP endpoint. It states that the deprecated SSE endpoint and "the WebSocket endpoint are not covered by this check". The HTTP transport, by contrast, enables an origin check by default when the server is bound to localhost.

We did not build or run the extension, and we did not attempt to exploit any of these issues. The statements above describe source code at the named tags. They do not establish exploitability in a given deployment.

## The 1.13 line and Apicurio Registry

The fix for CVE-2026-149279 landed on 10 December 2026 as four separate commits, one each on `main`, `2.1.x`, `2.0.x` and `1.10.x`. Their messages cite the CVE. Releases 1.10.9, 2.0.5 and 2.1.1 were tagged the same day, and 3.0.0.Beta1 followed on 15 December.

The `1.13.x` branch received no commit. Its last change is dated 26 August 2026, the day 1.13.2 was tagged. In the 1.13.2 source, `ResourceTemplateManagerImpl.java` still builds the `([^/]+)` pattern that the fix removed.

| Line | Latest tag | CVE-2026-149279 fix | Transient counter |
| --- | --- | --- | --- |
| 1.10.x | 1.10.9 (10 Dec) | Yes | No |
| 1.13.x | 1.13.2 (26 Aug) | No | No |
| 2.0.x | 2.0.5 (10 Dec) | Yes | Yes |
| 2.1.x | 2.1.1 (10 Dec) | Yes | Yes |
| 3.0 | 3.0.0.Beta1 (15 Dec) | Yes | Yes |

Upstream Apicurio Registry uses 1.13.2. Its `main` branch (commit `b147494`, 25 December) and the tagged commits for releases 3.4.0 and 3.4.1 (10 and 14 December) all set `quarkus-mcp-server.version` to 1.13.2. Its MCP module pulls in the stdio, SSE and HTTP transports, not WebSocket.

Two findings narrow what that pin means. First, Apicurio's MCP module on `main` defines no `@ResourceTemplate` methods, and the ReDoS path runs only when resource templates are matched. Second, the 1.13.2 code has no `transient/` counter, so the CVE-2026-157950 pattern is not in that release. Red Hat lists its Apicurio Registry 3 build as affected by all three published CVEs but does not say which Quarkus MCP Server version that build ships. As of 29 December that is not publicly stated. Rescana's 25 December write-up already noted the 1.13.2 pin. It did not cover the missing 1.13.x backport or the absence of resource templates.

## Why dependency scanners may stay silent

The advisory records give automated tools little to match on. We read the raw records in the public `github/advisory-database` repository at commit `b49f08e` (29 December, 09:39 UTC).

- GHSA-29hv-q5hx-v4q6 (CVE-2026-157949), GHSA-fx5w-wpqg-ghcj (CVE-2026-157950) and GHSA-f729-c3jp-xc43 (CVE-2026-149279) are all unreviewed. All three have an empty `affected` list, so none names a Maven package or a version range.
- GitHub's documentation says Dependabot alerts are not created for unreviewed advisories.
- GHSA-5458-j6v7-mc99, the identifier Rescana gives for the CVE-2026-149279 fix, does not appear anywhere in the repository.
- The structured affected fields of the CVE records carry only a Red Hat product CPE, `cpe:/a:redhat:apicurio_registry:3`, plus a bare package name.

We did not run Dependabot, OWASP Dependency-Check or osv-scanner against a test project. Whether a given scanner maps these records to `io.quarkiverse.mcp` artifacts is untested here. The structured record fields give them no package or version data to match. We saw the same gap with SGLang earlier this month, described in [SGLang's 13 December CVEs](/sglang-december-cves-scanners-silent-unmerged-fixes/).

The project's published release notes page did not list 1.10.9, 2.0.5, 2.1.1 or 3.0.0.Beta1 when it was read on 29 December. Its newest dated entry was 2.1.0 from 23 November, below an undated 3.0.0 section marked TBD. None of the four CVE IDs appears on it.

## What to do now

There is no upstream release that fixes CVE-2026-157949 or CVE-2026-157950 as of 29 December 2026. Red Hat's CVE records list no workaround. The steps below follow from the code and records above. None is an official mitigation.

1. Find the version you ship. Check your build for `io.quarkiverse.mcp` artifacts and which `quarkus-mcp-server` version your BOM resolves.
2. If you are on 1.13.x and register resource templates, note that no 1.13.x release contains the ReDoS fix as of 29 December. The fixed releases are 1.10.9 (an older line), 2.0.5, 2.1.1 and 3.0.0.Beta1 (a beta). Every 2.x and 3.x release also contains the transient counter behind CVE-2026-157950, so weigh that before moving.
3. If you do not need the WebSocket transport, remove `quarkus-mcp-server-websocket`. If you need it, keep it off untrusted networks and away from browsers, since the project's docs say the DNS rebinding check does not cover it.
4. On the HTTP transport, treat every authenticated user as able to reach other users' stateless notification streams until a fix ships. Limit access to the endpoint to trusted users.
5. Do not rely on Dependabot or another scanner to flag these CVEs. Track the upstream repository and the Red Hat CVE pages directly.

## FAQ

**Is there a fix for CVE-2026-157950 in the Quarkus MCP Server?**

No. As of 29 December 2026 there is no upstream commit or release addressing it. The latest release is 3.0.0.Beta1, tagged 15 December, and it still contains the sequential `transient/` connection IDs.

**Which Quarkus MCP Server versions contain the CVE-2026-157950 code pattern?**

The counter-based transient ID first appears in a 16 June 2026 commit. It is present in tags 2.0.0 through 3.0.0.Beta1 and on `main`. We did not find it in 1.10.9, 1.11.0, 1.12.0, 1.13.0 or 1.13.2.

**Does CVE-2026-157949 affect the 1.x releases?**

The design the CVE describes, one shared map of pending server requests keyed by a sequential ID, exists in every tag we checked from 1.10.9 to 3.0.0.Beta1. Red Hat publishes no version range, so the official affected range is unknown as of 29 December.

**What is CVE-2026-157951?**

It is the ID on Red Hat Bugzilla 2605088 for missing Origin and Host validation on the WebSocket transport's upgrade handshake. As of 29 December it has no CVE List record, no CVSS score and no fixed version.

**Which version fixes CVE-2026-149279?**

The fix is in 1.10.9, 2.0.5 and 2.1.1, tagged on 10 December 2026, and in 3.0.0.Beta1. The 1.13.x branch did not receive it, and 1.13.2 still contains the vulnerable pattern.

**Is Apicurio Registry affected?**

Red Hat lists its build of Apicurio Registry 3 as affected by all three published CVEs, without versions. Upstream Apicurio Registry 3.4.1 pins Quarkus MCP Server 1.13.2. That version lacks the ReDoS fix, but Apicurio's MCP module defines no resource templates. It also does not contain the CVE-2026-157950 counter code.

**Will Dependabot alert on these CVEs?**

Not with the records as they stand on 29 December. The GitHub advisories for all three published CVEs are unreviewed and list no affected package. GitHub documents that unreviewed advisories do not generate Dependabot alerts.

**Is any of these CVEs being exploited?**

CISA's enrichment of all three published records lists exploitation as none. For CVE-2026-157950, CISA rates technical impact as total. None of the four IDs is in CISA's Known Exploited Vulnerabilities catalog in the `cisagov/kev-data` repository as of commit `766c416` (29 December, 02:12 UTC).

*Sources: [CVE-2026-157950 (Red Hat)](https://access.redhat.com/security/cve/CVE-2026-157950), [CVE-2026-157949 record](https://www.cve.org/CVERecord?id=CVE-2026-157949), [CVE-2026-157950 record](https://www.cve.org/CVERecord?id=CVE-2026-157950), [CVE-2026-149279 record](https://www.cve.org/CVERecord?id=CVE-2026-149279), [Red Hat Bugzilla 2605088](https://bugzilla.redhat.com/show_bug.cgi?id=2605088), [Red Hat Bugzilla 2596081](https://bugzilla.redhat.com/show_bug.cgi?id=2596081), [quarkus-mcp-server repository](https://github.com/quarkiverse/quarkus-mcp-server), [Apicurio Registry repository](https://github.com/Apicurio/apicurio-registry), [GitHub Advisory Database](https://github.com/github/advisory-database), [CVE List V5](https://github.com/CVEProject/cvelistV5), [Quarkus MCP Server release notes](https://docs.quarkiverse.io/quarkus-mcp-server/dev/release-notes.html), [CISA KEV data](https://github.com/cisagov/kev-data), [Rescana](https://www.rescana.com/post/quarkus-mcp-cve-2026-157950-cve-2026-157949-notification-stream-hijacking-response-forgery-restrict-access-now), [GitHub docs: Dependabot alerts](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependabot-alerts)*
