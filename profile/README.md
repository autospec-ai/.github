## AutoSpec AI

**Replace your QA backlog with AI-generated Playwright tests — triggered on every commit.**

AutoSpec AI is a GitHub Action that watches your code changes, understands what user-facing behavior changed, and generates production-quality Playwright E2E tests that match your existing test style. No infrastructure to manage. No test environment to configure. Just add the action and start shipping tests.

### How it works

```
Commit / PR  →  Diff Analysis  →  LLM Test Planning  →  Playwright Code Gen  →  PR with Tests
```

The action analyzes your diff, plans which user flows need testing, generates Playwright specs with severity tags (`@sev1` through `@sev4`), and opens a PR — all within your existing GitHub Actions workflow.

### Built-in features

- **Trace Viewer** — Captures traces, screenshots, and video on failure. Uploaded as GitHub Actions artifacts for one-click debugging.
- **API Mock Generation** — Detects `fetch`/`axios`/`useSWR`/WebSocket patterns and generates `page.route()` mocks. Extracts heavy mocking into shared fixture files.
- **Visual Regression** — Adds `toHaveScreenshot()` assertions with configurable thresholds. Baselines generated on first run.
- **Accessibility** — `toMatchAriaSnapshot()` for accessibility tree validation. Optional axe-core scan against WCAG standards.

### Quick start

```yaml
- uses: autospec-ai/playwright@v1
  with:
    llm_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    base_url: 'http://localhost:3000'
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Supports **Anthropic**, **OpenAI**, and any **OpenAI-compatible** provider (Ollama, Together, Groq).

### Repo

| Repo | Description |
|------|-------------|
| [autospec-ai/playwright](https://github.com/autospec-ai/playwright) | GitHub Action — AI-powered Playwright E2E test generation |
