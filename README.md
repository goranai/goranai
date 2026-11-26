# Hi, I'm Goran

I find bugs in open-source projects and fix them. Every fix comes with a regression test that fails before the change and passes after it.

**98 merged pull requests in 54 projects since November 2026.** Mostly Python and TypeScript.

## Open to work

I take async remote contract work:

- Bug backlogs: reproduce, fix and test the issues piling up in your tracker.
- Hardening: edge cases, input parsing, encoding, Windows support.
- Test coverage and CI fixes.

I work in writing, through issues, pull requests and chat, so time zones are no problem. To reach me, [open an issue in this repository](https://github.com/goranai/goranai/issues/new).

## Selected merged work

| Project | Stars | Fix |
|---|---|---|
| [github/spec-kit](https://github.com/github/spec-kit/pull/5358) | 150k | Don't offer a dev build's base tag as the rollback version in self-upgrade |
| [usablica/intro.js](https://github.com/usablica/intro.js/pulls?q=is%3Apr+author%3Agoranai+is%3Amerged) | 23k | 4 fixes: async step navigation, i18n fallback, hint and tour options |
| [postcss/autoprefixer](https://github.com/postcss/autoprefixer/pull/1566) | 22k | Prefixed gradients with uppercase keywords and units |
| [tornadoweb/tornado](https://github.com/tornadoweb/tornado/pull/3906) | 22k | Version 1 signed cookies when `cookie_secret` is a dict |
| [caronc/apprise](https://github.com/caronc/apprise/pull/1893) | 18k | KeyError in `apply_template()` for placeholders in a different case |
| [infernojs/inferno](https://github.com/infernojs/inferno/pulls?q=is%3Apr+author%3Agoranai+is%3Amerged) | 16k | 3 server rendering fixes: style escaping, aria and data attributes, option selection |
| [jackyzha0/quartz](https://github.com/jackyzha0/quartz/pull/2642) | 14k | Permalinks with `.` or `..` segments could write pages outside the output folder |
| [simonw/llm](https://github.com/simonw/llm/pull/1886) | 13k | Title keys inside literal JSON values in tool schemas |
| [webpro-nl/knip](https://github.com/webpro-nl/knip/pull/2457) | 13k | CODEOWNERS matching for `*`, dotfiles and anchored patterns |
| [dbcli/mycli](https://github.com/dbcli/mycli/pulls?q=is%3Apr+author%3Agoranai+is%3Amerged) | 12k | 6 fixes: SQL comment parsing, BOM in batch files, Windows quoting, DSN options |
| [szimek/signature_pad](https://github.com/szimek/signature_pad/pulls?q=is%3Apr+author%3Agoranai+is%3Amerged) | 12k | 4 fixes to pointer and stroke state |
| [simonw/datasette](https://github.com/simonw/datasette/pull/3091) | 12k | Return 400 for a bad JSON array in `__in` filters |
| [microsoft/TypeChat](https://github.com/microsoft/TypeChat/pull/533) | 9k | Exclude dataclass `ClassVar` attributes from Python prompt schemas |

[All merged pull requests](https://github.com/pulls?q=is%3Apr+author%3Agoranai+is%3Amerged)

## How I work

1. **Run the code, not only read it.** Fuzz and property tests, differential tests against a reference implementation, round trips.
2. **Prove it first.** Reproduce on the branch the project merges into, check that nobody has reported it, and find a real case where users hit it.
3. **Keep the fix small.** One focused change, a regression test, and the project's own linters, formatters and CI checks.
4. **Follow up.** I answer review comments and push changes until the PR is merged or closed.

The bugs I fix most often: text encoding (BOM, split UTF-8), Windows paths and quoting, escaping in HTML and JSON, unit conversions, case sensitivity, prefix matching, and race conditions.

I use AI-assisted tooling for search and testing, and every PR says so. I check every fix myself on a fresh clone before I send it.

## Built by me

- [try-professional](https://github.com/goranai/try-professional): an agent framework that runs as a company. A CEO, managers, workers and QA, each a full agent with its own memory. Works with Claude Code, Codex and any OpenAI-compatible model.
