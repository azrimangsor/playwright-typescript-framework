# Playwright TypeScript Framework

A lean starting point for independent UI and API tests. It uses Playwright Test,
TypeScript, shared fixtures, page objects, built-in HTML reporting, and a
configurable engineering dashboard.
No application accounts, secrets, or external reporting services are required.

## Framework at a glance

![Engineering dashboard preview showing run metrics, pass-rate history, browser and API project breakdown, and run health. Sample run data.](docs/assets/engineering-dashboard.png)

- Run UI tests in Chromium, Firefox, and WebKit, alongside isolated API tests.
- Reuse typed fixtures and page objects to keep test setup and UI interactions consistent.
- Turn Playwright JSON results into a self-contained dashboard with run history,
  project breakdowns, suite health, and searchable test results.
- Use the included GitHub Actions workflow to test, generate reports, and optionally
  publish the dashboard to GitHub Pages.

## Architecture overview

![Quality assurance architecture: reusable tests run against separate public UI and API services, produce reports and a dashboard, and support stakeholder review.](docs/assets/architecture.svg)

For presentations: [Download PNG](docs/assets/architecture.png) |
[Open SVG](docs/assets/architecture.svg).

The framework turns repeatable checks into evidence for QA leadership, delivery
teams, and business stakeholders. Browser tests check the Luno Malaysia website;
API tests check the separate JSONPlaceholder service. Reports show the tested
scope and outcomes, not a guarantee that the entire product is ready for release.
Failed tests remain failures even when a dashboard is generated. GitHub Pages
publishing is optional; release approval remains a team decision.

## Setup

Requires Node.js 24 or newer and npm.

```shell
npm ci
npx playwright install chromium firefox webkit
```

On Linux, use `npx playwright install --with-deps chromium firefox webkit`.

## Run tests

```shell
npm test
npm run test:ui
npm run test:api
npm run test:smoke
npm run test:regression
npm run typecheck
npm run test:list
npm run report
npm run dashboard
npm run test:dashboard
```

Run one browser, repeat tests, or debug a failure:

```shell
npm test -- --project=chromium
npm test -- --project=chromium --repeat-each=2
npm test -- --project=chromium --debug
```

The UI examples test the live, public [Luno Malaysia website](https://www.luno.com/en-my/)
without signing in. They are grouped by feature:

- `src/ui/luno/home.spec.ts`: navigation (header product menu, account links)
  and compliance (regulatory disclosure, risk warning).
- `src/ui/luno/market-prices.spec.ts`: search, category filtering, and asset
  chart timeframes.

The tests are read-only, and each receives a fresh browser context. The account
app (`luno.com/signup` and `/login`) sits behind Cloudflare bot protection, so
tests only check that the links point to it and never open it. The cookie banner
and the "view our local site?" prompt appear only in some regions;
`BasePage.dismissOverlaysWhenShown` dismisses them whenever they appear instead of
asserting them. The site ignores input until its scripts load, which can take
about 20s in Firefox and WebKit, so page objects retry interactions until the
expected outcome appears.

The API examples make read-only GET requests to
[JSONPlaceholder](https://jsonplaceholder.typicode.com/), covering a single post,
user filtering, and a missing post. API request contexts are also isolated and
disposed automatically by Playwright.

Public services require internet access and may be unavailable or rate-limited.
Live production content, regional behaviour, and bot protection can also change;
CI runners outside Malaysia may see different pages.
Failures are reported normally, not skipped or replaced with mocked successes.
Examples run with one worker by default to limit public-service traffic and
local browser resource usage. Override with `--workers` when appropriate.

## Structure

```text
playwright.config.ts             One config for UI and API projects
dashboard.config.json            Dashboard branding and history settings
scripts/dashboard.mts            Playwright JSON to standalone HTML dashboard
scripts/dashboard.test.mts       Dashboard generator regression checks
src/
  api/posts.spec.ts              Read-only public API examples
  fixtures/demo-data.ts          Shared, non-sensitive example data
  pages/base.page.ts             Shared site chrome: navigation, cookies, header, footer, retries
  pages/pageManager.page.ts      Composes the page objects for the pageManager fixture
  pages/home.page.ts             Luno home page (extends BasePage)
  pages/market-prices.page.ts    Luno market prices and search (extends BasePage)
  pages/asset-detail.page.ts     Luno asset detail and price chart (extends BasePage)
  ui/luno/*.spec.ts              UI examples grouped by feature
  utils/fixtures.ts              Typed page manager and test data fixtures
```

Every page object extends `BasePage`, so header, footer, cookie, and
retry behaviour are defined once. `PageManager` creates each page object for the
test's `page`; tests use the `pageManager` fixture, for example
`pageManager.marketPricesPage.openSearchResult(...)`, instead of constructing
page objects themselves.

Tests import `test` and `expect` from the shared fixture module. Add UI interactions
to page objects and assertions to tests. See
[suite classification](docs/playwright-suite-classification.md) for priorities,
tags, and placeholder Zephyr IDs.

## Configuration and reporting

The existing [Playwright config](playwright.config.ts) defines `chromium`,
`firefox`, `webkit`, and `api` projects. WebKit approximates Safari; it is not the
branded Safari browser. API tests do not launch a browser.

`BASE_URL` and `API_BASE_URL` override the example endpoints. Overrides must serve
the same Luno UI or JSONPlaceholder API contract until you adapt the page
objects and tests. For example, in PowerShell:

```powershell
$env:BASE_URL = 'https://www.luno.com/en-my/'
$env:API_BASE_URL = 'https://jsonplaceholder.typicode.com'
npm test -- --project=chromium --project=api
```

Environment files are not loaded automatically. Legacy local environment files,
authentication caches, and certificates are ignored and unused.

HTML reports are written to `playwright-report`. Failure screenshots and traces
are written to `test-results`; open a trace using
`npx playwright show-trace <trace-file>`. Reports are ignored by Git. Traces can
contain page content and request data; review them before sharing if you later
add authentication.

### Engineering dashboard

After running tests, generate the dashboard:

```shell
npm test
npm run dashboard
```

Open `dashboard/index.html` in your browser. The generated page is self-contained:
no external scripts, fonts, or reporting services are needed. It includes summary
metrics, pass-rate history, per-project execution breakdowns, suite health,
failure details, run context, and searchable/filterable test results. The
Playwright report link opens the existing report with trace and attachment details.
Keep `dashboard` and `playwright-report` beside each other when copying reports.

Customize `dashboard.config.json` instead of editing the generator:

| Setting | Purpose |
| --- | --- |
| `brandName` | Header, browser title, and footer branding (replace `YOUR BRAND` with your organization name) |
| `platformName` | Platform name beside the brand |
| `reportTitle` | Dashboard heading |
| `environment` | Display label, such as `test` or `staging`; does not change test endpoints |
| `accentColor` | Six-digit hex color for buttons and charts |
| `historyLimit` | Number of retained runs, from 1 to 100 |

The generator reads `test-results/results.json`, produced by the JSON reporter
in the existing Playwright config. To supply another report or branding file:

```shell
npm run dashboard -- path/to/results.json path/to/dashboard.config.json
```

Missing/invalid reports, configuration, or history cause an explicit error and a
nonzero exit code. Generating a dashboard from failing test results is supported;
it does not change the test command's exit status. Locally, run the generator
after a failed test command too.

Each project/test combination counts once, even when retried. Passed means an
expected Playwright outcome (including an explicitly expected failure). Flaky,
failed, and skipped outcomes are separate. Pass rate uses all tests, including
skipped tests, as the denominator; an empty run displays `N/A`. Duration is
elapsed run time, while individual test durations include all attempts. Green
requires all tests to have expected outcomes and no run-level errors. The
dashboard does not guess failure root causes or recovery timing.

Local history lives in the ignored `dashboard/history.json`; retain it between
runs, or remove it to reset the trend. Regenerating the same run replaces its
entry rather than duplicating it. Only available history is plotted.

#### AI Summary (optional)

Install the [GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
and sign in with `copilot login`. Copilot Free works with automatic model selection,
subject to its usage allowance. To generate a summary from PowerShell:

```powershell
$env:DASHBOARD_AI_SUMMARY = '1'
npm run dashboard
Remove-Item Env:DASHBOARD_AI_SUMMARY
```

Only the overall status, counts, and duration are sent to Copilot, not the raw
report, test names, error messages, or traces. The generated comment describes
the run and recommends a next step. Review it before sharing and use the copy
icon to copy the comment. The generated page still works offline. Without the
opt-in, generation requires no Copilot login. If Copilot generation fails, the
command reports an error without replacing the existing dashboard. Run again
without the opt-in to generate the dashboard alone.

### GitHub Actions

The existing `.github/workflows/playwright.yml` has three independent jobs:

1. **UI and API tests** installs dependencies and browsers, type-checks, runs all
   examples, and uploads `playwright-results` containing the Playwright report
   and raw test results.
2. **Generate dashboard** waits for UI/API tests to finish, downloads their
   results, checks the generator, and builds the dashboard, **even if tests
   fail**. Test failures remain failures; they are not masked. This job is
   skipped if tests never ran or the workflow was cancelled.
3. **Publish dashboard** pushes the generated site to the `gh-pages` branch using
   the pinned `peaceiris/actions-gh-pages` action and explicitly requests a Pages
   build, only for non-PR runs on the repository's default branch. It can publish
   failing test results as long as dashboard generation succeeded. Other
   branches and pull requests do not publish or overwrite the live site.

The **Generate dashboard** summary contains a download link to the
`engineering-dashboard` artifact, which includes `dashboard` and
`playwright-report`. Extract it and open `dashboard/index.html`. This artifact is
retained for 14 days; raw test results are retained for seven days. HTML artifacts
cannot be viewed directly inside GitHub Actions; browser-viewable links use
GitHub Pages.

#### Enable the clickable live dashboard

1. Allow GitHub Actions to write repository contents (repository/organization
   policies and branch rules must allow `GITHUB_TOKEN` to push to `gh-pages`).
2. Push this workflow to the default branch, or run **Playwright Tests** manually
   on that branch. The first successful publish creates `gh-pages`.
3. In repository **Settings > Pages > Build and deployment**, set **Source** to
   **Deploy from a branch**, select **gh-pages**, and select **/(root)**. This is
   required even though the workflow creates the branch. Do not select
   **GitHub Actions** for this branch-based deployment.
4. If required, approve/configure the `github-pages` environment to allow
   deployments from the default branch.
5. Rerun the workflow after configuring Pages. The publishing job reports a
   clear error until it can verify branch-based Pages settings. A `GITHUB_TOKEN`
   push alone does not trigger a Pages build, so the job explicitly requests
   one through the GitHub API.
6. Once the Pages build completes, open the Actions run summary. Under **Publish
   dashboard**, click **View dashboard for this run**.

The workflow no longer calls `actions/configure-pages` or `actions/deploy-pages`.
A `Get Pages site failed: Not Found` error from the old workflow indicates Pages
was not enabled/configured; it does not mean dashboard generation failed.
Branch publishing still requires the one-time Pages setup above.

By default, links use `https://<owner>.github.io/<repository>`. Set the repository
Actions variable `PAGES_URL` to your actual site root for a custom domain,
enterprise Pages host, or an `<owner>.github.io` repository hosted at the domain
root. Do not include `/dashboard` or a run path in that variable.

The Pages branch contains:

```text
index.html                              Redirect to the latest dashboard
dashboard/                              Latest published dashboard
playwright-report/                      Latest Playwright report and attachments
history/history.json                    Summary history restored by future runs
runs/<run-number>/<attempt>/dashboard/   Dashboard snapshot for that run
runs/<run-number>/<attempt>/playwright-report/
```

Only generated reports and the landing page are staged, not repository source
or the raw results directory. Each archived dashboard keeps its Playwright
report beside it, so relative links remain functional. Prior run directories
are preserved using `keep_files: true`; rerunning a job with the same run number
and attempt replaces that snapshot. Root/latest links change on each publish.
Links appear after the push to `gh-pages` and an accepted Pages build request;
the separate Pages build must still complete before new files are served.

**Visibility:** GitHub Pages may be publicly accessible even for a private
repository, depending on your plan and organization settings. Confirm access
controls before enabling it. Publishing also exposes the included Playwright
report and any screenshots, traces, or attachments it contains. Existing branch
files are retained, but this workflow overwrites the root landing page,
`dashboard`, `playwright-report`, `history/history.json`, and matching run paths.
Do not use it alongside a site using those paths. Archived reports remain in
`gh-pages` until manually removed; artifact retention does not remove published
files or Git history. Monitor repository/Pages size as reports accumulate.

History is restored from `gh-pages/history/history.json`, not an Actions cache.
The first run or a missing ledger starts new history with an explicit log
message; fetch errors and corrupt history fail normally. PRs/other branches can
read published history for their artifacts but never update it. Parallel builds
may restore the same history snapshot, so the trend is best-effort; publishing
is serialized and archived run directories are retained. Reruns have separate
attempt IDs. No custom repository secrets are needed. Test/dashboard generation
jobs have read-only repository access; only the publishing job receives
`contents: write` to push the reports branch and `pages: write` to verify settings
and request the Pages build.

Reports include test titles and error details. Review artifacts before sharing
if your tests handle sensitive data.

For assisted exploration, start the Playwright MCP server configured in
[.vscode/mcp.json](.vscode/mcp.json) through VS Code's MCP controls. Terminal and
CI test runs use the same Playwright configuration without depending on VS Code.

## Scope and future npm packaging

The application-specific tests, data, authentication, Zephyr publishing, AI exploration, and Allure integration are not included.
The dashboard uses the built-in Playwright JSON reporter and Node.js; only
Playwright, TypeScript, and Node.js types are development dependencies.

This is currently a runnable framework template, **not a publishable npm library**.
`private: true` prevents accidental publication. A later packaging step should
define the public API, package name, build outputs, exports, and consumer setup
before enabling publication. Existing local secrets are not erased from Git
history by this cleanup; review repository history before publishing it.
