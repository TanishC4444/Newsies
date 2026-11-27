# Newsies

A command-line pipeline that reads RSS feeds, extracts article text in Chromium, summarizes with a local GGUF model, and exports JSON and readable briefs.

## Get the source

```sh
git clone --filter=blob:none https://github.com/TanishC4444/Newsies.git
cd Newsies
```

Use a supported Python version for the component. For virtual environments, Windows activation is `.venv\Scripts\activate`; macOS/Linux activation is `source .venv/bin/activate`.

## Setup

Requires Python 3.11+, Chromium, and a compatible local GGUF model.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
playwright install chromium
python newsbrief.py --help
```

For a small extraction-only run, use `python newsbrief.py "https://feeds.bbci.co.uk/news/rss.xml" --max 1 --no-nlp`. To summarize, provide `--model /absolute/path/to/model.gguf`; weights are not bundled.

The help lists feed URL, model path, context budget, article limit, and export options. Use a small article limit first; browser extraction and local inference can be slow. The detailed guide includes an example command.

## Verified status

The actual JSON-recovery and context-truncation helpers passed offline fixtures. Full article extraction, model loading, and summary quality were not tested during this pass. Source-specific selectors can break when publishers change pages.

Keep generated corpora, downloaded models, and bundled executables separate from the source used for a portfolio demonstration.

[Detailed project guide](docs/project-guide.md)
