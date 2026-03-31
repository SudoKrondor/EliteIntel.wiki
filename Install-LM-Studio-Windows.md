## 🪟 Local LLM - Windows Setup (LM Studio)

Running a local LLM keeps everything private, offline, and free (beyond electricity and hardware). Think of it as the difference between running a game on your own rig vs. streaming it from the cloud - lower latency, no subscriptions, no one snooping on your loadout.

LM Studio is an alternative to Ollama. It uses the same models and serves the same OpenAI-compatible API that Elite Intel talks to. Pick whichever you prefer - you can even switch between them in settings.

It requires [LM Studio](https://lmstudio.ai) and a capable GPU.

---

### Minimum Hardware

To run Elite Dangerous *and* the LLM on the **same machine**, you need at minimum an **NVIDIA RTX 3060 with 12 GB VRAM**. That's the floor - it'll run, but don't expect headroom to spare.

### Recommended Models
(Running Game and LLM on the same GPU)


| Model                       | VRAM Required | Notes                                                                               |
|-----------------------------|---|-------------------------------------------------------------------------------------|
| `tulu-3.1-8b-supernova` Q4_K_M | 6 GB | Best bet, best choice. matrixportalx/Tulu-3.1-8B-SuperNova-Q4_K_M-GGUF specifically |
| `qwen3` 8B                  | 8 GB | Expect hallucinations and missed commands                                           |
| `qwen2.5` 14B               | 24 GB | Might work better if you have the hardware for it                                   |


> **Tip:** You can point Elite Intel at an LM Studio instance running on a **separate PC** on your network. If you have a home lab or a spare box with a good GPU, that's a great option - the game PC doesn't carry the load at all.

---

### Step 1 - Install LM Studio

Open **PowerShell** and run:

```powershell
irm https://lmstudio.ai/install.ps1 | iex
```

This installs the `lms` CLI and the LM Studio runtime. The installer will add `lms` to your PATH automatically - open a **new** PowerShell window after it finishes for the changes to take effect.

Verify it worked:

```powershell
lms --help
```

> **Note:** If you already have the LM Studio desktop app installed, the `lms` CLI comes bundled with it - you may already have it. Try `lms --help` first before running the install script.

---

### Step 2 - Download a Model

Search for and download a model interactively:

```powershell
lms get tulu3
```

LM Studio will show you available quantizations and let you pick one. Not sure which to choose? See the **Which Quantization Should I Pick?** section below.
I use `matrixportalx/Tulu-3.1-8B-SuperNova-Q4_K_M-GGUF` Once it is downloaded and extracted it will become `matrixportalx/tulu-3.1-8b-supernova`

Other models:

```powershell
lms get qwen3
lms get qwen2.5-14b
```

To see all models you've downloaded:

```powershell
lms ls
```

---

### Step 3 - Start the Server

Load a model and start the inference server:

```powershell
lms load <model-name> --context-length 8192
lms server start
```

Verify it's running - open a browser or another PowerShell window and hit:

```
http://localhost:1234/v1/models
```

You should get back a JSON list of loaded models. The model ID string in that response is what you'll put in Elite Intel's **LLM Model** field - it'll be something like `tulu-3.1-8b-supernova`.

To stop the server:

```powershell
lms server stop
```

> ⚠️ **Important:** The LM Studio server does **not** survive reboots. You need to run `lms server start` again after each restart, or use one of the auto-start options below.

---

### Step 4 - (Optional) Auto-Start on Boot

There are two ways to keep the server running across reboots.

#### Option A - Desktop App (Easiest)

If you have the LM Studio desktop app installed, this is the simplest path:

1. Open LM Studio and press **Ctrl + ,** to open Settings.
2. Check **"Run LLM server on login"**.
3. From now on, closing the app minimizes it to the system tray and keeps the server running. It restores automatically on next login.

This is the recommended approach for most Windows users. The app handles everything.

#### Option B - Task Scheduler (Headless / No GUI)

If you'd rather not run the desktop app, you can use Windows Task Scheduler to auto-start the server at login.

1. Press **Win + R**, type `taskschd.msc`, press Enter.
2. Click **Create Task** in the right panel.
3. **General tab:** Give it a name like `LM Studio Server`. Check **"Run with highest privileges"**.
4. **Triggers tab:** Click New → **"At log on"** → OK.
5. **Actions tab:** Click New → **"Start a program"**.
   - Program/script: `%USERPROFILE%\.lmstudio\bin\lms.exe`
   - Add arguments: `server start`
6. Click OK to save.

To also load a specific model automatically, create a small batch file instead and point the Action at that:

```batch
@echo off
%USERPROFILE%\.lmstudio\bin\lms.exe daemon up
%USERPROFILE%\.lmstudio\bin\lms.exe load your-model-name --yes --context-length 8192
%USERPROFILE%\.lmstudio\bin\lms.exe server start
```

Save it as `start-lmstudio.bat` somewhere permanent (e.g. `C:\Scripts\`) and point the Task Scheduler Action at that file instead.

---

### 🧠 Which Quantization Should I Pick?

When you run `lms get`, LM Studio shows you a list of quantization options for the model. These are compressed versions of the original model weights - think of it like video bitrate. Higher = better quality, bigger file, more VRAM.

| Quantization | File Size (8B model) | Quality                                       | Recommendation                   |
|---|---|-----------------------------------------------|----------------------------------|
| `Q2_K` | ~3 GB | Noticeably degraded                           | Forget about it                  |
| `Q4_K_M` | ~5 GB | Probably will work, but I would not bet on it | ✅ Recommended for 12 GB VRAM     |
| `Q6_K` | ~6.6 GB | Better choise                                 | Good option if you have headroom |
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
| Auto-start | Runs as a Windows service automatically | Desktop app setting, or Task Scheduler |
| Model source | Ollama library | HuggingFace (GGUF) |

There is no Modelfile equivalent in LM Studio. To set context length, pass it at load time:

```powershell
lms load your-model-name --context-length 8192 --gpu max
```

`--gpu max` tells LM Studio to offload as much as possible to your GPU, which is what you want.

---

### Step 5 - Wire It Up in Elite Intel

Head to the **Settings tab** in Elite Intel:

- Leave the **LLM Key** field blank (local LM Studio doesn't need one).
- **LLM Address** - set to `http://localhost:1234/v1/chat/completions`. If LM Studio is on another machine, replace `localhost` with that machine's IP.
- **LLM Model** - paste in the model ID string from `http://localhost:1234/v1/models`. It will look something like `Tulu-3.1-8B-SuperNova-Q8_0.gguf`.
- **Command LLM** - set to the same model ID for command handling.
- **Query LLM** - set to the same or a larger model ID if you're running two different models.
- Hit **Stop → Start** on the AI tab to apply changes.

---

Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
