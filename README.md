# PromptCraft

PromptCraft is a desktop app for creating, refining, and exporting AI prompts and agent skills. It supports Gemini API models and local Ollama models.

## Download

Download the Windows executable from the latest release:

**[Download PromptCraft v1.1.0](https://github.com/JAKE-BIT-ski/PromptCraft/releases/download/v1.1.0/PromptCraft.exe)**

For release details, see [PromptCraft v1.1.0](https://github.com/JAKE-BIT-ski/PromptCraft/releases/tag/v1.1.0).

## Features

- Generate prompts from rough ideas
- Refine existing prompts
- Export `SKILL.md` files with YAML frontmatter
- Test and select available Gemini models
- Use local Ollama models
- Check for newer GitHub releases

## Run from Source

```bash
pip install -r requirements.txt
python prompt_p_bird.py
```

## Security

Do not commit API keys, OAuth credentials, settings, or generated history files. Keep `client_secret.json` and local settings outside the public source repository.
