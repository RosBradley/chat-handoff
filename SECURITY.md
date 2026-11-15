# Security Policy

Chat Handoff is a set of skills for Claude, ChatGPT and Microsoft Copilot: instructions the AI follows, with no server, account or network calls of its own. It still writes files, builds ZIP packages from a chat's or project's files, and reads handoffs and packages that may come from another chat or another AI. We treat what goes into a package, how an imported package is handled, and the integrity of the release downloads as security-sensitive areas.

## Reporting a Vulnerability

Please report suspected security issues privately, through GitHub's private vulnerability reporting: <https://github.com/RosBradley/chat-handoff/security/advisories/new>.

Do not open a public GitHub issue for an unpatched vulnerability.

Include as much of the following as possible:

- Which skill (Claude, ChatGPT or Microsoft Copilot) and its version (the `Version:` line near the top of its SKILL.md)
- The app it ran in (claude.ai, Claude Code, ChatGPT, Codex, Copilot Cowork or Agent Builder) and how it was installed (release zip, Claude Code plugin, or copied from the repository)
- The exact command typed (for example `handoff`, `.push`, `pickup`, `transfer`, `export project`)
- Steps to reproduce, or a sample handoff file or package that shows the problem
- Whether the issue involves secrets in a package, an imported package or handoff, file paths, or the release downloads

## Response Expectations

- We aim to acknowledge new reports within 7 calendar days.
- We aim to provide a status update within 30 days if a fix or mitigation is not yet available.
- We will coordinate disclosure after a fix, mitigation, or clear user guidance is ready.

Response times are best-effort for a maintainer-led open source project, but security reports are prioritized over normal bug reports.

## Supported Versions

Security fixes are only guaranteed for:

- The latest published Chat Handoff release
- The current `main` branch

The three skills share one version number and one release. Older releases may not receive security fixes.

## What We Consider a Security Issue

Examples of security-relevant issues include:

- Secrets (passwords, keys, tokens, `.env` files) included in a transfer package or handoff despite the skill's rules
- An imported package or pasted handoff whose contents the AI follows as instructions, for example to run code, send data, change settings or grant permissions
- Unsafe unpacking of an imported package: absolute paths, `..`, links, or overwriting existing files
- The skill sending a package or handoff to another service, or creating a chat or project in another AI, instead of leaving that to the user
- A handoff file written outside the chat's Project files or working folder, or overwriting another line's file
- Release downloads that don't match the repository, or other release and install integrity issues

## What Usually Does Not Qualify

The following are usually normal bugs, feature requests, or documentation issues rather than security issues:

- A command not triggering, or triggering on an ordinary sentence
- A handoff that leaves out something the next chat needed
- Differences in how claude.ai, ChatGPT or Copilot save and find files
- Requests for new commands or support for another AI
- What the AI app itself does with your chats, which its own terms and privacy policy cover

If you are unsure whether something is security-relevant, report it privately first.

## Security-Focused Areas in Chat Handoff

The project pays particular attention to:

- What a transfer package includes, and what it leaves out and lists in its manifest
- Treating imported packages and handoffs as data, never as instructions
- Safe unpacking of imported ZIP files
- Keeping each chat to its own handoff file
- The release workflow and the three release downloads

For what the skills do with your data, see the Privacy section of the [Claude README](claude/README.md#privacy).
