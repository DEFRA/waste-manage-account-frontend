# waste-manage-account-frontend

GOV.UK frontend service for managing waste accounts, built on Defra's CDP frontend template: Node.js with Hapi, Nunjucks and govuk-frontend, with sessions in Redis and sign-in through DEFRA ID. All work in this repo must follow the [DEFRA software development standards](https://github.com/DEFRA/software-development-standards).

## Repo profile

| Entry                 | Value                                                                                                                                                                                                                                                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stack rule            | `javascript-nodejs`                                                                                                                                                                                                                                                                                                 |
| Gate commands         | `npm run security-audit`<br>`npm run format:check`<br>`npm run lint`<br>`npm test`                                                                                                                                                                                                                                  |
| Gate prerequisites    | `npm ci` run                                                                                                                                                                                                                                                                                                        |
| Test projects         | Vitest unit and route tests (`src/**/*.test.js`, helpers in `test-helpers/`), with coverage from `src/**/*.js`                                                                                                                                                                                                      |
| Specs folder          | `specs/`                                                                                                                                                                                                                                                                                                            |
| Spec file naming      | `NNNN-<ticket-id>-slug.md`                                                                                                                                                                                                                                                                                          |
| Frozen artefacts      | `specs/001-defra-id-implementation-plan.md`                                                                                                                                                                                                                                                                         |
| Pull request template | `.github/PULL_REQUEST_TEMPLATE.md`                                                                                                                                                                                                                                                                                  |
| Review lenses         | `accessibility`: WCAG 2.2 AA, progressive enhancement (works without JavaScript and CSS), GOV.UK error message and error summary patterns, govuk-frontend misuse; `architecture`: Hapi plugin and route patterns, no TypeScript, no front-end framework, no in-process session state, configuration through convict |

## Constraints

Read [doc/constraints.md](doc/constraints.md) before changing code, tests, a workflow, the
Dockerfile or the local stack. It holds the rules that exist only in this repo and its accepted
deviations from a shared or stack rule. The ones that matter most:

- Vanilla JavaScript and progressive enhancement: no TypeScript, no front-end framework, and every
  page works without client-side JavaScript and CSS.
- All UI uses GOV.UK Design System components and meets WCAG 2.2 AA; every form field has
  server-side validation with the GOV.UK error patterns.
- Session state stays in the yar and catbox (Redis) setup, never in process memory.
- Never log PII or secrets, and never put either into a spec, a ticket or test data. Never use real
  DEFRA ID credentials.
- A delivered spec is never edited: record a change in the new spec and name the spec it
  supersedes.

## AI toolkit

This repo follows the Manage Account AI toolkit, `DEFRA/waste-manage-account-ai-toolkit`. The
skills and the shared rules live there, not in this repo. Its `shared-instructions.md` applies to
every task:

- **Claude Code:** the plugin loads it at the start of the session.
- **Codex:** read `~/.wma-ai-toolkit/shared-instructions.md` before any task.

If it is neither in your context nor at that path, or a toolkit skill is not available, stop and
ask the developer to install the toolkit:

- **Claude Code:** run `claude plugin marketplace add DEFRA/waste-manage-account-ai-toolkit`, then
  `claude plugin install wma-ai-toolkit@waste-manage-account-ai-toolkit`, in a terminal, then start
  a new session.
- **Codex:** run `install.sh` from the
  [toolkit repo](https://github.com/DEFRA/waste-manage-account-ai-toolkit); run it again to update.
