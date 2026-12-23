# CoverCraft

**English** · [Deutsch](README.de.md)

Upload your CVs, paste a job link, and get a cover letter as a PDF.

## What it does

- Reads the job posting from a link, or takes it from the browser extension (LinkedIn, Indeed, Glassdoor, StepStone, XING)
- Picks the CV that fits the posting best
- Writes the cover letter with a language model and saves it as a PDF
- Works with a local model (Ollama, the default), so your CV does not have to leave your computer. Gemini, Claude and OpenAI are also supported.

**Stack:** React and Vite, Python and Flask, BeautifulSoup, fpdf2, browser extension (Manifest V3), GitHub Actions

## Run it

Backend:

```bash
cd backend
pip install -r requirements.txt
python app.py
```

Frontend, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Choose the model with environment variables:

| Variable | Meaning |
|---|---|
| `LLM_PROVIDER` | `ollama` (default), `gemini`, `claude` or `openai` |
| `OLLAMA_MODEL` | local model, default `llama3.2` |
| `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` | only for the provider you use |

To use the extension, open the extensions page of a Chromium browser, turn on developer mode and load the `extension` folder.

## Good to know

Always read the letter before you send it: a language model can invent details. Some job sites block automatic reading. In that case, use the extension.
