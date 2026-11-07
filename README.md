# AZYL.inference

**Your models, on your hardware.** Run local models on your own GPU without the command line.

AZYL.inference installs and runs [Ollama](https://ollama.com) for you, loads models when they're asked for and lets them go when they're not, and puts every setting that matters on one page, with a friendly face on whatever is running. It's one small Rust program (about 6 MB) with its web app built in, opened as its own window.

![The AZYL.inference status page: the pixel mascot above "vesper is working", 17.4 GB all on GPU, 16K context, GPU 99% busy, with tiles for status, address, loaded models and VRAM](docs/status-working.webp)

More at **[azyl.ai/inference](https://azyl.ai/inference/)**.

## What it does

- **Ollama without the terminal.** One click installs Ollama from its official GitHub release (with the ROCm libraries for AMD cards) into your home folder, no admin password. AZYL starts it, stops it, updates it and restarts it after a crash. Downloads are checked against GitHub's published SHA-256.
- **Dynamic loading.** A model loads when an app asks for it and unloads once it's idle. Keep one loaded, preload the ones you need when the engine starts, or load and unload by hand.
- **Concurrency and context, on a page.** Parallel requests per model, models in memory at once, default context window (4K to 256K), how long idle models stay loaded, flash attention, context cache precision, queue size. Save, and it restarts the engine for you.
- **Settings stored in the model.** Context window, sampling and system prompt are saved into the model, so every app gets them, including apps on the OpenAI-compatible endpoint, which can't ask for a context size themselves. Make a named copy for each agent, or rename a model; no files are duplicated.
- **Bring your models.** Import the GGUFs LM Studio downloaded (vision projectors included, keeping the sampling each file recommends), any GGUF file, or pull from the Ollama library and Hugging Face.
- **From your phone.** One switch publishes it privately on your tailnet with Tailscale. Only your Tailscale account gets in, with no password and nothing open to the internet. There's an Android app.
- **A status page to leave open.** The AZYL dot sleeps when nothing's loaded, raises its shield while a model loads, waits with big eyes when one is ready and gets busy while it generates. Live VRAM, RAM and GPU load are right underneath.
- **Chat** with any model to try it, with thinking shown and tokens per second.

## Download

From [**Releases**](https://github.com/planetwally/azyl.inference/releases/latest):

| File | For |
|---|---|
| `azyl-inference-<version>-linux-x86_64.tar.gz` | Linux on x86_64 with glibc 2.39 or newer: Fedora 40+, Ubuntu 24.04+, Debian 13+ |
| `azyl-inference-<version>.apk` | Android 11+ (the app opens your AZYL.inference over Tailscale) |
| `SHA256SUMS` | Checksums for both |

macOS and Windows builds aren't available yet.

## Install (Linux)

```sh
tar xzf azyl-inference-*-linux-x86_64.tar.gz
cd azyl-inference-*-linux-x86_64
./install.sh --at-login     # or ./install.sh to start it only when you open it
```

That adds **AZYL Inference** to your app menu and the `azyl-inference` command: `azyl-inference` opens it, and `azyl-inference start | stop | restart | status | logs` manage the server. On first run it offers to install Ollama; if you already run one, choose **Use an Ollama that's already running**.

It runs as your user, in a systemd user service, and listens on `127.0.0.1:8092` only. Settings live in `~/.config/azyl-inference/`, Ollama in `~/.local/share/azyl-inference/`, models in `~/.ollama/models`. `./install.sh --remove` uninstalls it and keeps all three.

The download contains no source code: the program, its installer and launcher, the Android app, the license and the third-party notices.

## The Android app

Turn on **Engine settings → Remote access** (needs [Tailscale](https://tailscale.com) on the computer and the phone). On your phone, open the address it shows, add `android.apk`, and allow the install. Or install the `.apk` from the release directly. The app asks for that address once and remembers it.

## License

AZYL.inference is free for **noncommercial** use under the [PolyForm Noncommercial License 1.0.0](LICENSE.md): personal use, research, study, hobby projects, and use by charities, schools and public bodies. You may modify it and share it for those purposes too. **Commercial use, including commercial use of a modified version, needs a separate license**; ask at [wally@azyl.ai](mailto:wally@azyl.ai).

The program includes open-source components under their own licenses; see `THIRD-PARTY-NOTICES.txt` in the download. Ollama isn't included; AZYL.inference downloads it from its official release when you ask.

Copyright (c) 2026 Wally Koscielny · [azyl.ai](https://azyl.ai)
