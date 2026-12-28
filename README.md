# Pebble: Local LLM Chat — setup files

Setup files for the **Pebble: Local LLM Chat** Chrome extension. Pebble chats with small open models (GGUF via
llama.cpp) that run on your own computer, so your conversations never leave it.

A Chrome extension cannot run AI models by itself. This one-time setup adds the local engine Pebble talks to.

## Download

| Platform | File |
|---|---|
| Windows 10/11 | [Pebble-Setup.cmd](https://github.com/oshyam/pebble-localLLM-release/releases/latest/download/Pebble-Setup.cmd) |
| macOS (Apple Silicon or Intel) | [Pebble-Setup.command](https://github.com/oshyam/pebble-localLLM-release/releases/latest/download/Pebble-Setup.command) |

The extension's setup screen links here and picks the right file for you.

## Run it

- **macOS (recommended — no Gatekeeper popup):** open Terminal (`⌘ Space`, type `Terminal`, press Enter) and run:
  ```bash
  curl -fsSL https://github.com/oshyam/pebble-localLLM-release/releases/latest/download/Pebble-Setup.command -o /tmp/pebble-setup.sh && sh /tmp/pebble-setup.sh && rm /tmp/pebble-setup.sh
  ```
  If you downloaded `Pebble-Setup.command` directly instead and macOS blocks it, click **Done** →
  **System Settings → Privacy & Security → Open Anyway**, or run `sh ~/Downloads/Pebble-Setup.command`.
- **Windows:** open `Pebble-Setup.cmd`. If Chrome warns, choose *Keep*; if Windows SmartScreen asks, choose
  *More info → Run anyway*.

Wait for "Done!", then go back to Chrome. Pebble continues by itself.

## What it does

Everything is installed for your user only. No admin rights are needed.

1. Copies the Pebble runtime into `%LOCALAPPDATA%\LocalLLM-chat\runtime` (Windows) or
   `~/Library/Application Support/LocalLLM-chat/runtime` (macOS).
2. Downloads a private copy of Node.js 22 from `nodejs.org` and checks it against the official SHA-256 list.
3. Registers the Chrome native-messaging connection `com.smk.localllm_chat`, which only the Pebble extension may use
   (on Windows, one registry value under `HKCU\Software\Google\Chrome\NativeMessagingHosts`).
4. Downloads llama.cpp's `llama-server` from its official GitHub releases and checks its published SHA-256.

Nothing is installed if a checksum does not match. Running it again repairs the install and keeps your chats and models.

## Uninstall

Run the file with `--uninstall`, then remove the extension in Chrome. Chats and models are kept in the data folder;
delete the `LocalLLM-chat` folder to remove them too.

```bash
# Windows (Command Prompt, in your Downloads folder)
Pebble-Setup.cmd --uninstall

# macOS (no downloaded file needed)
curl -fsSL https://github.com/oshyam/pebble-localLLM-release/releases/latest/download/Pebble-Setup.command -o /tmp/pebble-setup.sh && sh /tmp/pebble-setup.sh --uninstall && rm /tmp/pebble-setup.sh

# macOS (if you kept the downloaded file)
sh ~/Downloads/Pebble-Setup.command --uninstall
```

## Verify your download

```bash
shasum -a 256 -c SHA256SUMS.txt          # macOS / Linux
certutil -hashfile Pebble-Setup.cmd SHA256   # Windows, compare with SHA256SUMS.txt
```

The files are plain batch/PowerShell and shell scripts you can read in any text editor. The Pebble runtime is embedded
in them as gzip + base64 data.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Contributing and security

Found a bug or have an idea? See [CONTRIBUTING.md](.github/CONTRIBUTING.md). Report security problems privately
using [SECURITY.md](.github/SECURITY.md). Everyone taking part follows the [Code of Conduct](.github/CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE)
