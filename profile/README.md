<h1 align="center"><a href="https://gaphunterlabs.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GapHunterLabs/.github/main/profile/banners/header-dark.png"><img src="https://raw.githubusercontent.com/GapHunterLabs/.github/main/profile/banners/header-light.png" alt="Gap Hunter Labs. Performance and security audits for your internal tooling. Zero friction." width="100%"></picture></a></h1>

I'm [Joel Díaz](https://github.com/kendjm), and Gap Hunter Labs is my engineering practice. I audit
JetBrains plugins and JVM tooling, review the security of repositories, and build local-first IDE
tools. My working rule: **I reproduce it, I measure it, then I claim it.**

**[Services and pricing](https://gaphunterlabs.com)** · [Tool catalog](https://gaphunterlabs.com/catalog/) · [JetBrains Marketplace](https://plugins.jetbrains.com/vendor/gap-hunter-labs) · [VS Code Marketplace](https://marketplace.visualstudio.com/publishers/GapHunterLabs) · [contact@gaphunterlabs.com](mailto:contact@gaphunterlabs.com)

## Fixes you can check

| Ticket | Pull request | Outcome |
| --- | --- | --- |
| [IJPL-257919](https://youtrack.jetbrains.com/issue/IJPL-257919) | [#3696](https://github.com/JetBrains/intellij-community/pull/3696) | Integrated. Blocking time cut from about 2.2 s to 1 ms or less. |
| [IDEA-279282](https://youtrack.jetbrains.com/issue/IDEA-279282) | [#3698](https://github.com/JetBrains/intellij-community/pull/3698) | Integrated. A Java inspection now suggests `Map.remove(key, value)`. |
| [IDEA-279659](https://youtrack.jetbrains.com/issue/IDEA-279659) | [#3699](https://github.com/JetBrains/intellij-community/pull/3699) | Integrated. A Java inspection now reports `compareTo() == 0` used for equality. |
| [IJPL-257909](https://youtrack.jetbrains.com/issue/IJPL-257909) | [#3701](https://github.com/JetBrains/intellij-community/pull/3701) | Open. 689 to 931 ms down to 8 to 22 ms. |
| [IJPL-257908](https://youtrack.jetbrains.com/issue/IJPL-257908) | [#3694](https://github.com/JetBrains/intellij-community/pull/3694) | Open. 157 ms down to 0 ms. |
| [IDEA-393501](https://youtrack.jetbrains.com/issue/IDEA-393501) | None, report only | Fixed by JetBrains. |

I also reported 10 dependency advisories in
[reactive-commons-go](https://github.com/bancolombia/reactive-commons-go/issues/5), fixed upstream.
More in my [engineering evidence](https://gaphunterlabs.com/engineering-evidence/).

## Services

Fixed scope, written delivery, asynchronous by default.

| Service | What you get |
| --- | --- |
| [Plugin performance audit](https://gaphunterlabs.com/plugin-performance-audit/) | UI freezes, typing lag and high CPU in your IntelliJ Platform plugin, reproduced, measured and patched, at a fixed price. |
| [Dependency security review](https://gaphunterlabs.com/dependency-security-review/) | A read-only review of your dependencies and CI/CD workflows at a fixed price: known CVEs, dependency confusion and workflow permissions, with a fix for each. |
| [Custom plugin inspections](https://gaphunterlabs.com/custom-plugins-inspections/) | Static-analysis inspections for your codebase, as a plugin your team installs and runs in CI. |

## Tools

Most of my plugins and extensions are free. These are the paid and freemium ones, licensed through
the JetBrains Marketplace.

| Plugin | What it does | Model |
| --- | --- | --- |
| [OpenAPI Companion](https://gaphunterlabs.com/catalog/openapi-companion/) | Resolves `$ref` against local files and warns on every one that does not resolve. | Paid |
| [Mermaid Companion](https://gaphunterlabs.com/catalog/mermaid-companion/) | Syntax highlighting and validation for `.mmd` and `.mermaid` files. | Freemium |
| [Ansible Companion](https://gaphunterlabs.com/catalog/ansible-companion/) | Encrypts and decrypts Ansible Vault files in the editor. | Freemium |
| [React Native Companion](https://gaphunterlabs.com/catalog/react-native-companion/) | Runs React Native commands and Metro from a tool window without freezing the IDE. | Freemium |
| [API Security Companion](https://gaphunterlabs.com/catalog/api-security-companion/) | Local API security checks for Java and Kotlin: hardcoded secrets, plaintext HTTP, TLS misconfiguration. | Freemium |
| [Firestore Companion](https://gaphunterlabs.com/catalog/firestore-companion/) | Browses and edits Firestore collections and documents in a tool window. | Freemium |
| [Refactor Simulator](https://gaphunterlabs.com/catalog/refactor-simulator/) | Previews a rename in an in-memory sandbox before any file changes. | Freemium |

Two free ones worth a look:
[Background ReadAction Freeze Companion](https://gaphunterlabs.com/catalog/background-readaction-freeze-companion/),
the inspection behind IDEA-393501, and [ghl-jail](https://gaphunterlabs.com/ghl-jail/), which limits a
command-line tool to one project folder (Windows, no admin rights, no install).

## Sponsor

Sponsorship pays for the fixes I send upstream and keeps my free tools working. It never changes a
finding or a report. See [levels](https://gaphunterlabs.com/sponsors/). With their permission, I list
sponsors here.

If a tool of mine saved you time, a star on GitHub helps other developers find it:
[repositories](https://github.com/orgs/GapHunterLabs/repositories).

<!-- Sponsors go here. Add one line per sponsor: [Name](url) -->

Security reports: [security policy](https://gaphunterlabs.com/security/).
