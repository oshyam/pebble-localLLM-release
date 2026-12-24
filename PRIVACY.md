# Privacy Policy — Pebble: Local LLM Chat

_Last updated: December 24, 2026_

Pebble is a Chrome extension plus a companion runtime that runs AI models on your own computer. It is built so that
your data stays on your device.

## What Pebble does not do

- No accounts, no analytics, no telemetry, no ads, no tracking.
- No cloud AI. Your prompts and the model's replies are processed on your computer by llama.cpp.
- Pebble does not sell, share or transfer user data to anyone.

## Data stored on your computer

- **Conversations, settings and downloaded models** are stored in the Pebble data folder
  (`%LOCALAPPDATA%\LocalLLM-chat` on Windows, `~/Library/Application Support/LocalLLM-chat` on macOS).
- **Extension preferences** (for example theme and per-site widget settings) are stored in Chrome's extension storage.
- A random access token lets the extension talk to the runtime. It is stored in your user profile folder.

## Web page content

When you use a feature that works on a page, such as summarizing the current page, rephrasing selected text, or the
floating chat widget, the relevant page text is sent **only to the Pebble runtime on your computer**
(`127.0.0.1`). Access to sites is optional and requested only when you turn these features on.

## Network connections

The extension itself only connects to the local runtime on `127.0.0.1`. The setup file and runtime connect to the
internet only to download software and models you ask for:

- `nodejs.org` — Node.js, during setup
- `github.com` / `api.github.com` — llama.cpp, during setup
- `huggingface.co` — the AI model you choose to download

These services see your IP address and the file requested, as with any download. No conversation data is sent.

The optional OpenAI-compatible local API is off by default and, when enabled, listens on your own computer only.

## Reports and feedback

The in-app "Report" page opens your own email client with a draft. Nothing is sent unless you send that email.

## Removing your data

Run the setup file with `--uninstall`, remove the extension in Chrome, and delete the `LocalLLM-chat` folder.

## Contact

myworkplaceservice+reportpebblelocalLLM@gmail.com
