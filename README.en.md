# QA Pulse

[![CI](https://github.com/A1rlay/qa-pulse/actions/workflows/ci.yml/badge.svg)](https://github.com/A1rlay/qa-pulse/actions/workflows/ci.yml)

[Español](README.md) · **English**

A test results dashboard. It receives **Playwright** JSON reports, stores every run in **MySQL**, and
shows the pass/fail trend and which tests are **flaky**.

Built with **Ruby on Rails 8.1** as the final project for a university Web Systems course. The interface
is in Spanish.

![QA Pulse dashboard with the latest run and the trend of the last 20](docs/images/dashboard.webp)

## What you can see

| Page | What it shows |
|---|---|
| **Projects** | All projects with mini trend charts, plus the API token and a ready-to-copy `curl` command |
| **Dashboard** | Latest run, a chart of the last 20 runs and the flaky tests. Refreshes every 10 s without a reload |
| **Run** | Every result, filterable by status, with the error of each failure. CSV export |
| **Test history** | The last 20 states of one test, and its durations |
| **Compare** | What changed between two runs: new failures, fixed, newly flaky, removed and slower tests |
| **Insights** | Test search, run duration, slowest tests and a failure heatmap |

It also has branch filters, an SVG status badge for READMEs and a
[GitHub Actions workflow](docs/ci/github-actions-playwright.yml) ready to copy.

## When is a test flaky?

Within the project's **last 10 runs**, a test is flaky if either is true:

1. Playwright marked it flaky (it failed, then passed on retry), **or**
2. it switched between passed and failed **at least twice**. Skipped runs don't count.

A test that passed and then fails every time switched only once, so it is reported as a regression, not
as flaky. The rule is in [`flaky_detector.rb`](app/services/flaky_detector.rb).

## Design choices worth a look

- **Totals never come from the client.** They are counted from the stored results, and a MySQL `CHECK`
  constraint rejects totals that don't add up.
- **A report is saved in one transaction**, so a failed upload never leaves half a run.
- **Test identity is a SHA-256 of file + title + browser**, which gives a small, exact index.
- **API errors follow RFC 9457** (`application/problem+json`).
- **Security:** bearer tokens compared in constant time, strict Content-Security-Policy, CSRF on forms,
  a 10 MB upload limit, and CSV cells that spreadsheets can't run as formulas.

## Run it

You need Ruby 3.3+ and MySQL 8 (or MariaDB 10.4+).

```bash
docker run -d --name qapulse-mysql -p 127.0.0.1:3306:3306 -e MYSQL_ALLOW_EMPTY_PASSWORD=yes mysql:8.4

bundle install
bin/rails db:setup      # creates the database and a demo project with 15 runs of 30 tests
bin/rails server        # http://127.0.0.1:3000
bin/demo_upload         # in another terminal: uploads a real report and the dashboard updates itself
```

## Send your own results

```bash
npx playwright test --reporter=json > playwright-report.json

curl -X POST "http://127.0.0.1:3000/api/v1/projects/<slug>/runs?branch=main&commit_sha=<sha>" \
  -H "Authorization: Bearer <api_token>" \
  -H "Content-Type: application/json" \
  --data-binary @playwright-report.json
```

## Tests

```bash
bundle exec rspec    # parser, API, flaky rule, comparison, insights, pages
bin/e2e              # end-to-end in a real browser (Playwright in Docker), with the server running
```

The [Spanish README](README.md) has the full API reference, the data model and the architecture diagram.
