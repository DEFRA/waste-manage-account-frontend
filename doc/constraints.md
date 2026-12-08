# Constraints of waste-manage-account-frontend

Rules that exist only in this repo, and its accepted deviations from the shared and stack rules of
the [Manage Account AI toolkit](https://github.com/DEFRA/waste-manage-account-ai-toolkit).
[AGENTS.md](../AGENTS.md) sends an AI coding tool here before it changes code, tests, a workflow,
the Dockerfile or the local stack. Where a line here disagrees with a toolkit rule, this file wins.

## What does not apply

- Nothing yet. Every DEFRA criterion in the toolkit's rules applies to this repo.

## Code

- Vanilla JavaScript only: no TypeScript, no `.ts` files, no type annotations and no JSDoc-driven
  type checking introduced as a workaround, without a formally approved exception.
- No front-end frameworks (React, Vue, Angular and the like). Progressive enhancement: every page
  works without client-side JavaScript and without CSS.
- All UI uses GOV.UK Design System components (govuk-frontend). Never hand-roll a component the
  Design System provides, and preserve the accessibility behaviour of govuk-frontend components
  when customising their templates.
- The server framework is [Hapi](https://hapijs.com/), kept on its current major version. Follow
  the existing plugin and route patterns in `src/server`. Templates are Nunjucks, rendered through
  `@hapi/vision`.
- ES modules throughout: the package is `"type": "module"`. CommonJS only where a dependency
  genuinely requires it.
- Session state lives in the existing yar and catbox (Redis) setup, never in process memory.
- Configuration is read through convict in `src/config`.
- Every form field has server-side validation with the GOV.UK error message and error summary
  patterns.
- **Accepted deviation:** `eslint.config.js` sets neostandard's `noStyle: true` and Prettier owns
  formatting (`npm run format`), as in the CDP frontend template. Do not change either
  configuration without a team decision.
- The `.npmrc` settings `save-exact`, `ignore-scripts` and `min-release-age=7` must not be
  weakened. Node stays on the Active LTS in `.nvmrc`.
- Audit events that record user actions for compliance use `@defra/cdp-auditing`; they neither
  replace nor duplicate application logs.

## Tests

- Unit tests are Vitest (`npm test`, `npm run test:watch`), with coverage through
  `@vitest/coverage-v8` reported from `./coverage/lcov.info`. Coverage stays at or above 90% and
  never decreases.
- This repo has no automated journey or accessibility suite yet. Accessibility and browser criteria
  are checked by "How to test" steps in the pull request: keyboard navigation, axe with no new
  violations, and the page with JavaScript and CSS disabled.

## Security, configuration and logging

- Authentication is DEFRA ID; locally it is the DEFRA ID stub in the Compose stack (README,
  "DEFRA ID authentication"). Never use real DEFRA ID credentials in tests, specs or pull requests.
- Per-environment configuration comes from environment variables declared in
  `src/config/config.js`, set by CDP, never baked into the image.
- Logging is pino with `@elastic/ecs-pino-format` through hapi-pino. Use the configured logger,
  never `console`.

## Continuous integration

- The pull request check is `.github/workflows/check-pull-request.yml`, job `Run Pull Request
Checks`: the tests with coverage, `npm run security-audit` (`npm audit --audit-level=critical`),
  the Docker image build and the SonarQube Cloud scan. `publish.yml` and `publish-hotfix.yml` call
  the CDP build action.
- `main` is protected by repository rulesets: the `Run Pull Request Checks` status check up to date
  with `main`, two approving reviews (a new push dismisses stale approvals, and the latest push
  needs an approval from someone other than its author), all review threads resolved, signed
  commits, and no force pushes or deletion.
- SonarQube Cloud project `DEFRA_waste-manage-account-frontend`, configured by
  `sonar-project.properties`.
- Dependabot raises grouped update pull requests weekly for npm and GitHub Actions;
  `.github/dependabot.yml` is the source of truth for the groups and the schedule.

## Containers and the local stack

- The `Dockerfile` is a multi-stage build in the CDP frontend pattern: `defradigital/node-development`
  for development and `defradigital/node` for production, both from the `PARENT_VERSION` build arg.
  Keep `PARENT_VERSION` in step with the Node version in `.nvmrc`. The production stage installs
  with `npm ci --omit=dev` and runs as the `node` user.
- `compose.yml` is the source of truth for the services of the local stack; read it rather than
  rely on a list here.

## Git and pull requests

- The generated files left out of the size count are `package-lock.json` and Vitest `*.snap`
  snapshots: `git diff --numstat origin/main...HEAD -- . ':!package-lock.json' ':!*.snap'`. They are
  not frozen artefacts; a change to either is reviewed like any other.
- "How to test" names the stub user to sign in as (role, organisation, enrolment) and includes an
  accessibility step: keyboard navigation, axe, and the page without JavaScript and CSS.
- The release version lives in the CDP tag and the `SERVICE_VERSION` environment variable, not in
  `package.json`.

## Local procedures

### Specs

Specs live in `specs/`, named `NNNN-<ticket-id>-slug.md` and titled `<ticket-id>: Title`. The
delivered `specs/001-defra-id-implementation-plan.md` predates that naming and keeps its name. A
delivered spec (its work merged) is a record of what was built and why: never edit it. When new
work changes something it decided, record the change in the new spec and name the spec it
supersedes. A new spec is written with the toolkit's `spec-clarify` skill; how its work is sliced
into pull requests is the skill's and the toolkit's rule, and this repo adds nothing to it.
