## 🐧 Local LLM - Linux Setup (LM Studio)

Running a local LLM keeps everything private, offline, and free (beyond electricity and hardware). Think of it as the difference between running a game on your own rig vs. streaming it from the cloud - lower latency, no subscriptions, no one snooping on your loadout.

LM Studio is an alternative to Ollama. It uses the same models and serves the same OpenAI-compatible API that Elite Intel talks to. Pick whichever you prefer - you can even switch between them in settings.

It requires [LM Studio](https://lmstudio.ai) and a capable GPU.

---

### Minimum Hardware

To run Elite Dangerous *and* the LLM on the **same machine**, you need at minimum an **NVIDIA RTX 3060 with 12 GB VRAM**. That's the floor - it'll run, but don't expect headroom to spare.

> **Tip:** You can point Elite Intel at an LM Studio instance running on a **separate PC** on your network. If you have a home lab or a spare box with a good GPU, that's a great option - the game PC doesn't carry the load at all.

---

### Recommended Model

| Model | VRAM Required | Notes |
|---|---|---|
| `tulu-3.1-8b-supernova` Q4_K_M | ~5 GB | ✅ Recommended. Fast, accurate, works great for commands and queries. |
| `tulu-3.1-8b-supernova` Q8_0 | ~8.5 GB | Higher quality, if you have the VRAM headroom. |
| `qwen3` 8B | ~8 GB | Experimental. Expect occasional missed commands and hallucinations. |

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

### Step 2 - Download the Model

```shell
lms get matrixportalx/Tulu-3.1-8B-SuperNova-Q4_K_M-GGUF
```

To see all models you've downloaded:

```shell
lms ls
```

---

### Step 3 - Start the Server

Load the model and start the inference server:

```shell
lms load tulu-3.1-8b-supernova --context-length 8192 --gpu max
lms server start
```

`--gpu max` tells LM Studio to offload as much as possible to your GPU, which is what you want.

Verify it's running:

```shell
curl http://localhost:1234/v1/models
```

You should get back a JSON list of loaded models. The model ID string in that response is what you'll put in Elite Intel's **LLM Model** field.

To stop the server:

```shell
lms server stop
```

> ⚠️ **Important:** The LM Studio server does **not** survive reboots. You need to run `lms server start` again after each restart, or set up the optional auto-start below.

---

### Step 4 - (Optional) Auto-Start on Boot

If you want LM Studio to start automatically, set it up as a systemd service. Replace `YOUR_USERNAME`, `YOUR_UID`, and `your-model-name` with your actual values.

First, find your user ID:

```shell
id -u YOUR_USERNAME
```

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
ExecStartPre=/bin/sleep 30 # <--- load the model in to warm VRAM, cold load will cause it to run slower. ;)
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

---

### Step 5 - Wire It Up in Elite Intel

Head to the **Settings tab** in Elite Intel:

- Leave the **LLM Key** field blank (local LM Studio doesn't need one).
- **LLM Address** - set to `http://localhost:1234/v1/chat/completions`. If LM Studio is on another machine, replace `localhost` with that machine's IP.
- **LLM Model** - paste in the model ID string from `curl http://localhost:1234/v1/models`.
- **Command LLM** - set to the same model ID.
- **Query LLM** - set to the same model ID.
- Hit **Stop → Start** on the AI tab to apply changes.

---

Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
