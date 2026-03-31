## 🪟 Local LLM - Windows Setup

Running a local LLM keeps everything private, offline, and free (beyond electricity and hardware). Think of it as the difference between running a game on your own rig vs. streaming it from the cloud - lower latency, no subscriptions, no one snooping on your loadout.

It requires [Ollama](https://ollama.com) and a capable GPU.

---

### Minimum Hardware

To run Elite Dangerous *and* the LLM on the **same machine**, you need at minimum an **NVIDIA RTX 3060 with 12 GB VRAM**. That's the floor - it'll run, but don't expect headroom to spare.

### Recommended Models
(Running Game and LLM on the same GPU)

| Model         | VRAM Required | Notes                                                                  |
|---------------|---------------|------------------------------------------------------------------------|
| `tulu3:8b`    | 6 GB          | Works for both command and query LLMs. Minimum viable setup.           |
| `qwen3.5:9b`  | 8 GB          | May missfire commands, excpect occasional hallucinations               |
| `qwen2.5:14b` | 24 GB         | If you have the hardware to run this. At least 24FB ram, dedicated GPU |

> **Tip:** You can point Elite Intel at an Ollama instance running on a **separate PC** on your network. If you have a home lab or a spare box with a good GPU, that's a great option - the game PC doesn't carry the load at all.

---

### Step 1 - Install Ollama

- Go to 👉 [https://ollama.com/download](https://ollama.com/download) 👈 (Windows option shown automatically).
- Download and run `OllamaSetup.exe`. No admin rights required.
- Ollama installs to `%LOCALAPPDATA%\Programs\Ollama`, adds itself to your PATH, and runs quietly in the system tray. It auto-starts on login - you don't have to do anything.

---

### Step 2 - Pull a Model

Open **Command Prompt** or **PowerShell** and run:

```shell
ollama pull tulu3:8b
```
or (experimental)
```shell
ollama pull qwen3.5:9b
```


Or go bigger if your GPU can handle it:

```shell
ollama pull qwen2.5:14b
ollama pull qwen2.5:32b
```

---

### Step 3 - (Optional) Tune the Configuration

Out of the box Ollama works fine, but if you want to squeeze more performance or share VRAM with Elite Dangerous, this is where you do it.

On Windows, Ollama reads its config from **user environment variables** instead of a service file.

1. Right-click tray icon → **Quit** (or kill it in Task Manager first - changes don't apply to a running instance).
2. Open **Settings** → search **"environment variables"**.
3. Click **"Edit environment variables for your account"**.
4. Click **New** for each variable below and add them one at a time:

| Variable | Value         | Notes                                                                                                           |
|---|---------------|-----------------------------------------------------------------------------------------------------------------|
| `OLLAMA_MAX_VRAM` | `12000000000` | allocates 12 GB for ollama - adjust to your GPU                                                                 |
| `OLLAMA_DEBUG` | `0`           | No need for debug logs                                                                                          |
| `OLLAMA_NUM_PARALLEL` | `2`           | Two paralell requests to avoid collisions                                                                       |
| `OLLAMA_MAX_LOADED_MODELS` | `1`           | Don't keep stale models in VRAM                                                                                 |
| `OLLAMA_CONTEXT_LENGTH` | `8192`        | Default context window                                                                                          |
| `OLLAMA_NUM_GPU_LAYERS` | `0`, '20'      | 0 means run on CPU only (slow) more than 0 means load layers to GPU. Ommit this variable to run entirely on GPU |


5. Click **OK** to save. Restart Ollama from the Start Menu or tray.

---

### 🧠 What Do All These Settings Actually Do?

New to LLMs? Here's the plain-English breakdown of what each knob controls and why it matters.

---

#### `OLLAMA_MAX_VRAM`

**What it is:** A hard cap on how much GPU VRAM Ollama is allowed to use, in bytes.

**Why it matters:** Without a cap, Ollama will happily grab as much VRAM as it wants - which is great for AI performance but terrible if you're also trying to run a game. Elite Dangerous needs VRAM too. Setting this to `12000000000` (12 GB) on a 24 GB card means the game gets the other 12 GB.

**Rule of thumb:**
- Running game + LLM on same GPU → set this to about half your VRAM
- Dedicated LLM machine → skip this or set it close to your full VRAM

---

#### `OLLAMA_NUM_PARALLEL`

**What it is:** How many requests Ollama handles at the same time.

**Why it matters:** Elite Intel is a single-user tool - there's only ever one of you talking to it. Setting this to `1` means Ollama doesn't waste VRAM pre-allocating slots for phantom extra users. More parallel = more VRAM used for nothing.

**Set it to:** `3` the app runs LLM requests asynchronously so you may end up with 2 or 3 in parallel.

---

#### `OLLAMA_MAX_LOADED_MODELS`

**What it is:** How many models Ollama keeps loaded in VRAM at once.

**Why it matters:** If you swap between models, Ollama by default may keep the old one loaded "just in case." On a tight VRAM budget, that's wasteful. Setting this to `1` forces it to unload the old model before loading a new one.

---

#### `OLLAMA_CONTEXT_LENGTH` - the big one

**What it is:** The default maximum number of tokens (roughly: words/word-pieces) the model can "see" at once - its working memory.

**Think of it like:** A notepad the AI keeps next to it while answering you. A bigger notepad means it can remember more of your conversation and reference more data. But bigger notepads take more VRAM.

**The catch:** This is the *default* for new model instances. If you create a custom Modelfile (see Step 4 below), the `num_ctx` parameter in that file **overrides this setting**. The Modelfile wins.

**Rule of thumb:**
- 2048 - tiny, fast, fine for short commands
- 8192 - sweet spot for most Elite Intel use cases ✅
- 8192+ - better for long analysis sessions, costs significantly more VRAM

---

#### `OLLAMA_KV_CACHE_TYPE`

**What it is:** The precision format used to store the model's "scratchpad" (called the KV cache) while generating a response.

**Why it matters:** As the AI generates each word, it stores some math from previous words so it doesn't have to redo that work. That storage is the KV cache, and it grows with context length - it can eat a surprising amount of VRAM.

By default it's stored at full `f16` (16-bit float) precision. You can quantize it down to save VRAM at a small quality cost:

| Setting | VRAM Usage | Quality |
|---|---|---|
| `f16` | Highest (default) | Full precision |
| `q8_0` | ~50% of f16 | Very close to full, barely noticeable difference |
| `q4_0` | ~25% of f16 | Noticeable only on very long contexts |

**Recommended:** `q8_0` is a solid middle ground. If you're really tight on VRAM, go `q4_0`. For most Elite Intel conversations you won't notice the quality difference.

---

### Step 4 - (Optional but Recommended) Optimize tulu3:8b for Gaming

If you're running `tulu3:8b` for both command and query LLMs, make a tuned gaming version. This bakes in the context and generation settings so Ollama always uses them, regardless of the service-level defaults.

Create a text file anywhere on your drive - call it `model.txt` or whatever you want. Put this in it:

```
FROM tulu3:8b

PARAMETER num_ctx 8192
PARAMETER num_predict 1024
PARAMETER temperature 0.7
```

Then open **Command Prompt** or **PowerShell** and run:

```shell
ollama create tulu3-gaming -f C:\path\to\model.txt
```

Restart Ollama (tray icon → Quit, then relaunch from Start Menu). In Elite Intel, set your model to `tulu3-gaming:latest` instead of `tulu3:8b`.

---

### 🧠 What Do the Modelfile Parameters Do?

#### `num_ctx` - Context Window (overrides `OLLAMA_CONTEXT_LENGTH`)

This is the same thing as `OLLAMA_CONTEXT_LENGTH` explained above, but set **per model**. When both are set, **this one wins**.

`8192` is the sweet spot for Elite Intel - enough to remember your session without bloating VRAM.

> ⚠️ **Important:** `num_ctx` in the Modelfile **overrides** `OLLAMA_CONTEXT_LENGTH` from the environment variables. If you set `OLLAMA_CONTEXT_LENGTH=8192` but your Modelfile says `num_ctx 4096`, the model runs at 4096. The Modelfile always wins.

---

#### `num_predict` - Max Output Length

**What it is:** The maximum number of tokens the model will generate in a single response before it stops, even if it's mid-sentence.

**Think of it like:** Telling the AI "you get X words to answer, then shut up."

**Why it matters for gaming:** You don't want the AI rambling for three paragraphs when you asked "what's the nearest station?" A cap of `1024` tokens is plenty for Elite Intel responses and stops the model from going off on tangents.

**The relationship with `num_ctx`:**
- `num_ctx` = how much it can *read* (input memory)
- `num_predict` = how much it can *write* (output limit)
- They don't cancel each other out - they control different ends of the conversation. Just make sure `num_predict` is less than `num_ctx` or things get weird.

**Rule of thumb:**
- `512` - short, snappy command responses (may fail on analysis)
- `1024` - allows detailed analysis responses ✅
- `2048`+ - only if you're asking for essays

---

#### `temperature`

**What it is:** How "creative" (random) vs. "focused" (deterministic) the model's responses are.

**Scale: 0.0 → 2.0**

| Value | Behavior |
|---|---|
| `0.0` | Robotic. Always picks the statistically "safest" word. Very predictable. |
| `0.7` | Balanced. Natural language, consistent, doesn't hallucinate much. ✅ |
| `1.0` | More creative, occasionally surprising or off-topic. |
| `1.5`+ | Chaotic. Fun for creative writing, bad for navigation commands. |

**For Elite Intel:** `0.7` is the sweet spot. Low enough to be reliable for voice commands, high enough to sound like a real copilot rather than a GPS with a firmware bug.
Note that the app will still set this to 0.1 for commands and 0.7 for queries.
---

### 🖥️ Got More Than One GPU? Pick Which One Ollama Uses

If you have multiple GPUs in your system (lucky you), you need to tell Ollama which one to park on. By default it'll grab whatever it finds first, which might be your gaming GPU while your secondary card sits idle.

Use the `CUDA_VISIBLE_DEVICES` environment variable. Add it the same way as the others (Settings → Environment Variables → New):

| Variable | Value | When to use it |
|---|---|---|
| `CUDA_VISIBLE_DEVICES` | `0` | Use the first GPU only |
| `CUDA_VISIBLE_DEVICES` | `1` | Use the second GPU only |
| `CUDA_VISIBLE_DEVICES` | `0,1` | Use both GPUs |

**How to figure out which GPU is which:**

Open **Command Prompt** and run:

```shell
nvidia-smi
```

GPUs are numbered starting from 0, top to bottom in the output. Your primary display adapter (the one your monitor is plugged into) is usually `0`.

**Common setups:**

- **Gaming GPU (0) + Dedicated AI card (1):** Set `CUDA_VISIBLE_DEVICES=1` so Ollama uses the AI card and leaves your gaming GPU alone. Elite Dangerous gets full VRAM on GPU 0.
- **Two powerful cards and you want max LLM performance:** Set `CUDA_VISIBLE_DEVICES=0,1`. Ollama will split the model across both. Only works if the model supports it and you're not gaming at the same time.
- **Only one GPU:** Don't set this at all. Doesn't matter.

> ⚠️ After adding or changing environment variables, you must **fully quit and restart Ollama** (not just close the window - right-click tray icon → Quit) for the changes to take effect.

---

### Step 5 - Wire It Up in Elite Intel

Head to the **Settings tab** in Elite Intel:

- Leave the **LLM Key** field blank (local Ollama doesn't need one).
- Check **☑ Use** next to the local LLM option for whichever role you want local (commands, queries, or both). Unchecking one routes that type to cloud - so you can mix local commands with a cloud query LLM if you want.
- **LLM Address** defaults to `localhost` (`http://localhost:11434/api/chat`). If Ollama is on another machine, replace `localhost` with that machine's IP or hostname.
- **LLM Port** defaults to `11434`. Change it if your setup uses a different port.
- **LLM URI** - don't forget `/api/chat` at the end if you're using Ollama.
- **LLM Model** - set to `tulu3-gaming:latest` if you made the custom model above, otherwise `tulu3:8b`.
- **Command LLM** - handles interpreting your voice commands. `tulu3-gaming:latest` works great here.
- **Query LLM** - handles data analysis. Same model works, but bigger models give better results if your GPU can handle it.
- Hit **Stop → Start** on the AI tab to apply changes.

---

Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
