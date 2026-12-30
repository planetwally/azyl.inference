# AZYL.inference

**Your models, on your hardware.** Run local models on your own GPU without the command line.

AZYL.inference runs GGUF models on [llama.cpp](https://github.com/ggml-org/llama.cpp), which it sets up for you, loads them when they're asked for and lets them go when they're not, and puts every setting that matters on one page, with a friendly face on whatever is running. [Ollama](https://ollama.com), [Strata](https://github.com/Niko1221/Strata) and other engines are optional, added from the app when you want them. It's one small Rust program (about 14 MB) with its web app built in, opened as its own window, in the same look as [azyl.ai](https://azyl.ai).

![The AZYL.inference engine page: the pixel mascot beside "vesper is working", with tiles for the engine status, its address, the loaded model and VRAM, and the loaded model with its Unload button](docs/status-working.webp)

More at **[azyl.ai/products/inference](https://azyl.ai/products/inference/)**.

## What it does

![Mission control: AZYL.agents and Codex CLI asking a model through AZYL.inference, which runs it on llama.cpp at 79 tokens a second, with the other models and a second engine asleep beside it](docs/mission-control.webp)

- **Choose your engines.** On a new computer, llama.cpp is set up in one click, from its official GitHub release for your card, checked against GitHub's SHA-256, into your home folder with no admin password. Tick any other engine then or later; switch one off and it simply leaves the app. Each shows what it will download and run before it does.
- **Mission control.** A live map of AZYL.inference, its engines and their models: which are loaded, which are being asked and by which app, and how fast each is writing; below it, requests, tokens, model loads and your GPU over a day, a week or a month.
- **One page for every model.** Whichever engine runs it, a model is set up, benchmarked, renamed and removed the same way, with its settings in the same places.
- **Taking turns.** A request that would change the model waits for the replies in progress instead of cutting them off, with your chat first, and says what it waits for.
- **Will it fit, and is it slow?** Before loading a llama.cpp model its page says whether it fits your card and the longest context that would; a model writing well below its benchmark is pointed out, with a stuck graphics clock as the reason when that's it.
- **Dynamic loading.** A model loads when an app asks for it and unloads once it's idle. Keep one loaded, preload the ones you need, or load and unload by hand.
- **Models from Hugging Face.** Search from the app, see before you download whether each quantization fits your GPU, and download it straight into your models folder, checked and resumable. A GGUF you already have is linked in, not copied; with Ollama on, its library and imports work too.
- **Concurrency and context, on a page** (Ollama). Parallel requests per model, models in memory at once, default context window (4K to 256K), how long idle models stay loaded, flash attention, context cache precision, queue size. Save, and it restarts the engine for you.
- **Settings stored in the model** (Ollama). Context window, sampling and system prompt are saved into the model, so every app gets them, including apps on the OpenAI-compatible endpoint, which can't ask for a context size themselves. Make a named copy for each agent, or rename a model; no files are duplicated.
- **More than one engine.** llama.cpp runs any GGUF from your folder, with a model's memory shown as VRAM, RAM and SSD; Strata runs large models such as Qwen4-35B-A3B, with every one of its launch options on the model's page; an optional engine runs a model too big for the GPU, with its experts in RAM. AZYL.inference orchestrates them: they take turns on the GPU, and all of them sit behind one OpenAI-compatible address that sends each request to the engine that runs its model.
- **One folder for every model.** Choose a Models folder and each engine reads from it or downloads into it; a move shows its plan first, copies, checks every file and only then removes the original.
- **Benchmark and tuning.** A model's page times how fast it reads a long prompt and writes a reply as it's set up now, and one button tries a few settings on your hardware and offers the fastest.
- **A request log.** Who asked which model, how long it waited and how fast the reply came. Facts only: never a prompt or a reply.
- **Chat** with any model, with thinking shown, tokens per second, files and pictures, memory through AZYL.memory and, if you turn it on, web search. Regenerate a reply or edit a message and every version is kept; **projects** group chats that share instructions and files. A **Memory** page beside it shows what AZYL.memory holds: claims and records, what waits for your review, and a search.
- **The web, pictures included.** With web search on (paste a Tavily or Brave key for a dependable search), a model reads pages and PDFs, and one that can see looks at the pictures on them.
- **A browser it can use.** A model opens sites, clicks and fills in forms, asking first; watch the tab and take over to sign in. It never reaches your own computer or network.
- **See what it builds.** Preview an HTML page a model writes, locked in so it can reach nothing; a model that can see may look at its own page and fix it.
- **Tools in chat.** Let a model list, search, read and write in folders you pick, and use tool servers you add (Model Context Protocol). It asks before it reads or changes anything, from your computer or your phone, and once it has read something of yours it asks before searching the web too.
- **Voice.** Speak a message and have replies read aloud, entirely on your computer's processor: nothing you say leaves it, and the model on your card isn't disturbed. Set it up from the app when you want it.
- **In the terminal.** `azyl` is the same app as a full-screen terminal client, with every engine, for a machine with no desktop or an SSH session.
- **From your phone.** One switch publishes it privately on your tailnet with Tailscale. Only your Tailscale account gets in, with no password and nothing open to the internet. There's an Android app.
- **A status page to leave open.** The AZYL dot sleeps when nothing's loaded, raises its shield while a model loads, waits with big eyes when one is ready and gets busy while it generates. Live VRAM, RAM and GPU load are right underneath.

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

That adds **AZYL Inference** to your app menu, the `azyl-inference` command (`azyl-inference` opens it, and `azyl-inference start | stop | restart | status | logs` manage the server) and `azyl`, the terminal client. On first run it asks which engines to set up (llama.cpp is always one of them); if you already run Ollama, choose **Use an Ollama that's already running**.

It runs as your user, in a systemd user service, and listens on `127.0.0.1:8092` only. Settings live in `~/.config/azyl-inference/`, the engines it installs in `~/.local/share/azyl-inference/`, models in `~/Models` (or wherever you keep your GGUF files), and Ollama's in `~/.ollama/models`. `./install.sh --remove` uninstalls it and keeps all of them.

The download contains no source code: the program, the terminal client, the installer and launcher, the Android app, the license and the third-party notices.

## The Android app

Turn on **Engine settings → Remote access** (needs [Tailscale](https://tailscale.com) on the computer and the phone). On your phone, open the address it shows, add `android.apk`, and allow the install. Or install the `.apk` from the release directly. The app asks for that address once and remembers it.

## License

AZYL.inference is free for **noncommercial** use under the [PolyForm Strict License 1.0.0](LICENSE.md): personal use, research, study, hobby projects, and use by charities, schools and public bodies. **Commercial use, and distributing it, changing it or building on it for any purpose, needs a separate license**; ask at [wally@azyl.ai](mailto:wally@azyl.ai).

Downloads up to version 1.21.0 came with the PolyForm Noncommercial License 1.0.0; those copies keep it.

The program includes open-source components under their own licenses, and its web app carries fonts under the SIL Open Font License; see `THIRD-PARTY-NOTICES.txt` in the download. No engine is included; AZYL.inference downloads each from its official release when you ask.

Copyright (c) 2026 Wally Koscielny · [azyl.ai](https://azyl.ai)
