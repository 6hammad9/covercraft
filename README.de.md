# CoverCraft

[English](README.md) · **Deutsch**

Lebensläufe hochladen, Stellenlink einfügen und ein Anschreiben als PDF erhalten.

## Funktionen

- Liest die Stellenanzeige über einen Link oder übernimmt sie aus der Browser-Erweiterung (LinkedIn, Indeed, Glassdoor, StepStone, XING)
- Wählt den Lebenslauf aus, der am besten zur Anzeige passt
- Schreibt das Anschreiben mit einem Sprachmodell und speichert es als PDF
- Funktioniert mit einem lokalen Modell (Ollama, Standard), sodass der Lebenslauf den eigenen Rechner nicht verlassen muss. Gemini, Claude und OpenAI werden ebenfalls unterstützt.

**Technik:** React und Vite, Python und Flask, BeautifulSoup, fpdf2, Browser-Erweiterung (Manifest V3), GitHub Actions

## Starten

Backend:

```bash
cd backend
pip install -r requirements.txt
python app.py
```

Frontend, in einem zweiten Terminal:

```bash
cd frontend
npm install
npm run dev
```

Das Modell wird über Umgebungsvariablen gewählt:

| Variable | Bedeutung |
|---|---|
| `LLM_PROVIDER` | `ollama` (Standard), `gemini`, `claude` oder `openai` |
| `OLLAMA_MODEL` | lokales Modell, Standard `llama3.2` |
| `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` | nur für den verwendeten Anbieter |

Für die Erweiterung die Erweiterungsseite eines Chromium-Browsers öffnen, den Entwicklermodus einschalten und den Ordner `extension` laden.

## Hinweise

Das Anschreiben vor dem Versenden immer selbst lesen, denn ein Sprachmodell kann Angaben erfinden. Manche Stellenportale blockieren das automatische Auslesen. Dann hilft die Erweiterung.
