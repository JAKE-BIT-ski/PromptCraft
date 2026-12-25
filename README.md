# PromptCraft

PromptCraft v1.2.0 is a browser-based tool for creating and refining AI prompts and exporting agent skills. The separate desktop app also supports local Ollama models.

## Web app

Open `index.html` in a browser, or publish the repository with GitHub Pages. The web app can create prompts, improve existing prompts, and generate downloadable `SKILL.md` files using Gemini.

The Gemini API Key is stored in the browser's localStorage when you choose to save it, and is sent directly from the browser to Google's Gemini API. Do not save your key on a shared device.

## Download

Download the Windows desktop executable from the [latest release](https://github.com/JAKE-BIT-ski/PromptCraft/releases).

## Features

- Generate prompts from rough ideas
- Refine existing prompts
- Export `SKILL.md` files with YAML frontmatter
- Select Gemini models in the web app
- Use local Ollama models in the desktop app
- Check for newer GitHub releases in the desktop app

## Run Desktop App from Source

```bash
pip install -r requirements.txt
python prompt_p_bird.py
```

## Security

Do not commit API keys, OAuth credentials, settings, or generated history files. Keep `client_secret.json` and local settings outside the public source repository.
