## 🐧 Local LLM - Linux Setup (LM Studio)

Running a local LLM keeps everything private, offline, and free (beyond electricity and hardware). Think of it as the difference between running a game on your own rig vs. streaming it from the cloud - lower latency, no subscriptions, no one snooping on your loadout.

LM Studio is an alternative to Ollama. It uses the same models and serves the same OpenAI-compatible API that Elite Intel talks to. Pick whichever you prefer - you can even switch between them in settings.

It requires [LM Studio](https://lmstudio.ai) and a capable GPU.

---

### Minimum Hardware

To run Elite Dangerous *and* the LLM on the **same machine**, you need at minimum an **NVIDIA RTX 3060 with 12 GB VRAM**. That's the floor - it'll run, but don't expect headroom to spare.

### Recommended Models
(Running Game and LLM on the same GPU)

| Model                       | VRAM Required | Notes                                             |
|-----------------------------|---|---------------------------------------------------|
| `tulu-3.1-8b-supernova` Q4_K_M | 6 GB | Best bet, best choice. matrixportalx/Tulu-3.1-8B-SuperNova-Q4_K_M-GGUF                           |
| `qwen3` 8B                  | 8 GB | Expect hallucinations and missed commands         |
| `qwen2.5` 14B               | 24 GB | Might work better if you have the hardware for it |

> **Tip:** You can point Elite Intel at an LM Studio instance running on a **separate PC** on your network. If you have a home lab or a spare box with a good GPU, that's a great option - the game PC doesn't carry the load at all.

---

### Step 1 - Install LM Studio

```shell
curl -fsSL https://lmstudio.ai/install.sh | bash
```

The installer drops everything into `~/.lmstudio/` and adds the `lms` CLI tool. After it finishes, add the CLI to your PATH:

```shell
# Add this to your ~/.bashrc
export PATH="$HOME/.lmstudio/bin:$PATH"
```

Then reload your shell:

```shell
source ~/.bashrc
```

Verify it worked:

```shell
lms --help
```

---

### Step 2 - Download a Model

Search for and download a model interactively:

```shell
lms get tulu3
```

LM Studio will show you available quantizations and let you pick one. Not sure which to choose? See the **Which Quantization Should I Pick?** section below.
I use `matrixportalx/Tulu-3.1-8B-SuperNova-Q4_K_M-GGUF` Once it is downloaded and extracted it will become `matrixportalx/tulu-3.1-8b-supernova`

Other models:

```shell
lms get qwen3
lms get qwen2.5-14b
```

To see all models you've downloaded:

```shell
lms ls
```

---

### Step 3 - Start the Server

Load a model and start the inference server:

```shell
lms load tulu-3.1-8b-supernova --context-length 8192 --gpu max
lms server start
```

`--gpu max` tells LM Studio to offload as much as possible to your GPU, which is what you want.

Verify it's running:

```shell
curl http://localhost:1234/v1/models
```

You should get back a JSON list of loaded models. The model ID string in that response is what you'll put in Elite Intel's **LLM Model** field - it'll be something like `Tulu-3.1-8B-SuperNova-Q8_0.gguf`.

To stop the server:

```shell
lms server stop
```

> ⚠️ **Important:** The LM Studio server does **not** survive reboots. You need to run `lms server start` again after each restart, or set up the optional auto-start below.

---

### Step 4 - (Optional) Auto-Start on Boot

If you want LM Studio to start automatically, set it up as a systemd service. Replace `YOUR_USERNAME` and `your-model-name` with your actual values.

First, find your user ID:

```shell
id -u YOUR_USERNAME
```

This is almost always `1000` on a single-user system, but verify - you'll need it for `XDG_RUNTIME_DIR` below.

Create the service file:

```shell
sudo nano /etc/systemd/system/lmstudio.service
```

Paste this in:

```ini
[Unit]
Description=LM Studio Server
After=network.target

[Service]
Type=oneshot
RemainAfterExit=yes
User=YOUR_USERNAME
Environment="HOME=/home/YOUR_USERNAME"
Environment="PATH=/home/YOUR_USERNAME/.lmstudio/bin:/usr/local/bin:/usr/bin:/bin"
Environment="XDG_RUNTIME_DIR=/run/user/YOUR_UID"
ExecStartPre=/home/YOUR_USERNAME/.lmstudio/bin/lms daemon up
ExecStartPre=/home/YOUR_USERNAME/.lmstudio/bin/lms load your-model-name --yes --context-length 8192 --gpu max
ExecStart=/home/YOUR_USERNAME/.lmstudio/bin/lms server start
ExecStop=/home/YOUR_USERNAME/.lmstudio/bin/lms server stop
ExecStopPost=/home/YOUR_USERNAME/.lmstudio/bin/lms daemon down

[Install]
WantedBy=multi-user.target
```

> ⚠️ **Why `XDG_RUNTIME_DIR`?** systemd runs services in a stripped-down environment that doesn't include your user session variables. LM Studio uses `XDG_RUNTIME_DIR` for IPC - without it, the service will fail silently even though `lms` works fine from your terminal. This is the most common reason the service fails when everything works manually.

Enable and start it:

```shell
sudo systemctl daemon-reload
sudo systemctl enable lmstudio.service
sudo systemctl start lmstudio.service
```

Verify it's running:

```shell
systemctl status lmstudio.service
curl http://localhost:1234/v1/models
```

> **Note:** If you had `lms` running manually before starting the service, you may see a "daemon is already running" warning in the logs. This is harmless - on a clean reboot it won't appear.

> **Troubleshooting:** If the service fails, check the journal:
> ```shell
> journalctl -xeu lmstudio.service --no-pager | tail -40
> ```
> If it says "Failed to load model", run `lms ls` and confirm the model name matches exactly what you put in the service file.

---

### Disable Ollama Auto-Start (if installed)

Ollama installs itself as an enabled systemd service by default. If you want to run LM Studio instead and start Ollama only on demand:

```shell
sudo systemctl disable ollama.service
sudo systemctl stop ollama.service
```

Start it manually when you need it:

```shell
sudo systemctl start ollama.service
```

---

### 🧠 Which Quantization Should I Pick?

When you run `lms get`, LM Studio shows you a list of quantization options for the model. These are compressed versions of the original model weights - think of it like video bitrate. Higher = better quality, bigger file, more VRAM.

| Quantization | File Size (8B model) | Quality                                       | Recommendation                   |
|---|---|-----------------------------------------------|----------------------------------|
| `Q2_K` | ~3 GB | Noticeably degraded                           | Forget about it                  |
| `Q4_K_M` | ~5 GB | Probably will work, but I would not bet on it | ✅ Recommended for 12 GB VRAM     |
| `Q6_K` | ~6.6 GB | Better choice                                 | Good option if you have headroom |
| `Q8_0` | ~8.5 GB | Go for it!                                    | ✅ Recommended for 24 GB VRAM     |

**What does the K mean?** The `K` variants use a smarter compression algorithm that preserves more accuracy than the older flat quants (`Q4_0`, `Q5_0`, etc). The letter after (`S`, `M`, `L`) is the size tier within that method - `M` is the sweet spot.

**Rule of thumb for your GPU:**
- 12 GB VRAM: grab `Q4_K_M`
- 24 GB VRAM: grab `Q8_0` and don't look back - you have the room and the quality difference is real

---

### 🧠 LM Studio vs. Ollama - What's Different?

Both serve the same OpenAI-compatible API that Elite Intel uses. The main practical differences:

| | Ollama | LM Studio |
|---|---|---|
| Default port | `11434` | `1234` |
| API path | `/api/chat` | `/v1/chat/completions` |
| Model tuning | Modelfile (per-model config baked in) | Context length set at load time via `lms load --context-length` |
| Auto-start | systemd service (built-in) | systemd service (manual setup) |
| Model source | Ollama library | HuggingFace (GGUF) |

There is no Modelfile equivalent in LM Studio. To set context length and GPU offload, pass them at load time:

```shell
lms load your-model-name --context-length 8192 --gpu max
```

`--gpu max` tells LM Studio to offload as much as possible to your GPU, which is what you want.

---

### Step 5 - Wire It Up in Elite Intel

Head to the **Settings tab** in Elite Intel:

- Leave the **LLM Key** field blank (local LM Studio doesn't need one).
- **LLM Address** - set to `http://localhost:1234/v1/chat/completions`. If LM Studio is on another machine, replace `localhost` with that machine's IP.
- **LLM Model** - paste in the model ID string from `curl http://localhost:1234/v1/models`. It will look something like `Tulu-3.1-8B-SuperNova-Q8_0.gguf`.
- **Command LLM** - set to the same model ID for command handling.
- **Query LLM** - set to the same or a larger model ID if you're running two different models.
- Hit **Stop → Start** on the AI tab to apply changes.

---

Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
