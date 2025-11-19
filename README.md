## JobSearchAgent

A small Streamlit app that uses Google GenAI (Gemini) with a browser automation layer (Playwright) to search Google for job results and collect first-page search results. The agent uses the GenAI "computer use" tools to suggest browser actions, the app executes those actions via Playwright, captures screenshots, and scrapes visible SERP items into a CSV-downloadable table.
 
---

## Features

- Use a Gemini computer-use-capable model to propose browser actions (navigate, click, type, scroll, etc.)
- Execute suggested actions in a real Chromium instance via Playwright
- Capture page screenshots and function-response blobs for the model loop
- Scrape Google first-page search results (title, link, snippet)
- Aggregate results across multiple keywords and export as CSV
- Safety allowlist (ALLOWED_HOSTS) to prevent navigation to non-authorized domains
- Streamlit UI with sidebar controls for keywords, query style, turns, and auto-approval

## Files

- `app.py` — main Streamlit application and logic (browser control, GenAI loop, scraping, CSV export)

## Requirements

- macOS / Linux / Windows
- Python 3.13+ (project uses features and the repository pyproject specifies Python >= 3.13)

Python packages used (from `app.py`):
- streamlit
- playwright
- python-dotenv
- google-genai (imported as `from google import genai` / `from google.genai import types`)

Note: package names and versions may vary — this README lists the runtime packages required by `app.py`.

## Environment variables

Create a `.env` file in the project root (or export env vars) with the following:

- `GOOGLE_API_KEY` — required. API key for Google GenAI (Gemini) services used by the app.
- `ALLOWED_HOSTS` — optional comma-separated hostnames to allow navigation to (defaults to `google.com`).

If `GOOGLE_API_KEY` is not present, the app halts early (Streamlit will stop the app). `ALLOWED_HOSTS` helps keep automated browsing constrained.

## Quick setup (recommended)

1. Create a virtual environment and activate it:

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install dependencies.

You can either install the minimal packages used by `app.py`:

```bash
pip install streamlit playwright python-dotenv google-genai
```

3. Install Playwright browser binaries (required for Playwright to control Chromium):

```bash
playwright install
```

4. Create a `.env` file with your API key and optional hosts:

```text
GOOGLE_API_KEY=your_api_key_here
ALLOWED_HOSTS=google.com
```

## Run the app

From the repository root (or the `JobSearchAgent` directory), start Streamlit:

```bash
streamlit run JobSearchAgent/app.py
```

This opens a Streamlit UI in your browser. Note: the Playwright browser launches with `headless=False` in the script, so you will see a controlled Chromium window. The app is configured with a page viewport of 1440×900.

## App usage (UI overview)

Sidebar controls:
- Job keywords — multiline input where each line is treated as a separate keyword/search
- Query style — `"<kw> jobs"` (default) or a site-filtered query like `site:linkedin.com/jobs "<kw>"`
- Ask agent to set "Past week" filter — toggles an instruction in the agent goal text
- Max agent turns per keyword — number of generate/execute cycles per keyword
- Auto-approve risky actions — if true, the app will automatically acknowledge model safety confirmations; otherwise the app will pause (Streamlit stops) when confirmation is required.

Main behavior when you click "Run search":
1. For each keyword, the app loads Google and captures an initial screenshot.
2. It composes a user goal and sends the current screenshot + goal to the GenAI model using `client.models.generate_content`.
3. The model returns candidate content with proposed function calls (computer use actions).
4. The script executes those actions in Playwright via `exec_calls`, collects function responses, sends them back into the loop, and captures updated screenshots.
5. After the set number of turns or when the model stops proposing actions, the app scrapes the SERP and aggregates results.
6. All collected rows can be viewed in a table and downloaded as a CSV.

## Output and artifacts

- Screenshots shown in the UI (Streamlit image components)
- Dataframe displayed in the UI with the scraped results
- CSV download button (generated with base64 data URI)

CSV columns: `keyword`, `title`, `link`, `snippet`.

## Safety and allowlist

- The script enforces an allowlist (`ALLOWED_HOSTS`) to avoid navigating to unexpected hosts. The default is `google.com`.
- If the model returns a safety decision requiring confirmation, the app logs the reason and will `st.stop()` unless `auto_confirm` is enabled.

## Troubleshooting

- Missing API key: the app prints the API key (for debugging) and will stop if `GOOGLE_API_KEY` is not set. Ensure `.env` or environment contains the key.
- Playwright errors: run `playwright install` and verify the Playwright package is installed in the active environment.
- GUI/Headless: app launches Playwright with `headless=False` so a visible browser will appear. Set to `headless=True` in `app.py` if you want headless runs (note: screenshots and interaction timing may differ).
- Permission or model errors: ensure the API key has access to the specified Gemini model and that your billing/account is configured correctly with Google Cloud.

## Notes for maintainers / next steps

- Consider extracting configuration (MODEL, viewport, browser options) into a small config file or CLI arguments.
- Add unit tests for scraping helpers (`scrape_google_serp`) and CSV export (`to_csv_download`) by mocking Playwright pages.
- Add a requirements file or pin dependencies to `pyproject.toml` for reproducible installs.

## License & Contributing

This repository does not include a license file. Add a LICENSE if you intend to open-source the project. Contributions: open an issue or PR describing the change.

---

If you'd like, I can also:
- generate a pinned `requirements.txt` from the environment,
- add a minimal `.env.example`, or
- add small tests for `scrape_google_serp` and `to_csv_download`.
