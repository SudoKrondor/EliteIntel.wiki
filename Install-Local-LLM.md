## Local LLM

Running a local LLM keeps everything private, offline, and free (beyond electricity and hardware). It requires [Ollama](https://ollama.com) and a capable GPU.

### Minimum Hardware
To run the game *and* Elite Intel on the **same machine**, you need at minimum an **NVIDIA RTX 3060 with 12 GB VRAM**. That's the floor - it'll run, but don't expect headroom to spare.

### Recommended Models
| Model | VRAM Required | Notes |
|---|---|---|
| `tulu3:8b` | 12 GB | Works for both command and query LLMs. Minimum viable setup. |
| `qwen2.5:14b` | 24 GB | Better query quality. RTX 3090 class recommended. |
| `qwen2.5:32b` | 2× 24 GB | Best results. Dedicated AI machine with load-balanced GPUs. |

> **Tip:** You can point Elite Intel at an Ollama instance running on a **separate PC** on your network. If you have a home lab or a spare box with a good GPU, that's a great option - the game PC doesn't carry the load at all.

---

## 🐧 Linux Setup

1. **Install Ollama:**
    ```shell
    curl -fsSL https://ollama.com/install.sh | sh
    ```

2. **Pull a model:**
    ```shell
    ollama pull tulu3:8b
    ```
    Or go bigger if your GPU can handle it:
    ```shell
    ollama pull qwen2.5:14b
    ollama pull qwen2.5:32b
    ```

3. **Optional: Tune the Ollama service.**
   Create or edit the systemd override file:
   ```shell
   sudo nano /etc/systemd/system/ollama.service.d/override.conf
   ```

4. **Example configuration:**
    ```shell
    [Service]
    Environment="OLLAMA_MAX_VRAM=18000000000"   # Limit VRAM usage (bytes)
    Environment="OLLAMA_DEBUG=0"                # 1 = on, 0 = off
    Environment="OLLAMA_NUM_PARALLEL=2"         # Max parallel processes
    Environment="OLLAMA_KV_CACHE_TYPE=q8_0"     # Cache parameters
    # Environment="OLLAMA_NUM_GPU_LAYERS=10"    # For layered models
    ```

That's it for Linux.

---

## 🪟 Windows Setup

1. **Install Ollama:**
   - Go to 👉[https://ollama.com/download](https://ollama.com/download)👈 (Windows option shown automatically).
   - Download and run `OllamaSetup.exe`. No admin rights required.
   - Installs to `%LOCALAPPDATA%\Programs\Ollama` and adds `ollama` to your PATH.
   - Ollama runs in the background (tray icon) and auto-starts on login.

2. **Pull a model** (open Command Prompt or PowerShell):
    ```shell
    ollama pull tulu3:8b
    ```
    Or go bigger:
    ```shell
    ollama pull qwen2.5:14b
    ollama pull qwen2.5:32b
    ```

3. **Optional: Tune the configuration.**
   - Quit Ollama first: right-click tray icon → Quit (or kill it in Task Manager).
   - Open **Settings → search "environment variables"**.
   - Click **Edit environment variables for your account**.
   - Add these one at a time (click New for each):
    ```
    OLLAMA_MAX_VRAM=18000000000     # Limit VRAM usage (bytes)
    OLLAMA_DEBUG=0                  # 1 = on, 0 = off
    OLLAMA_NUM_PARALLEL=2           # Max parallel processes
    OLLAMA_KV_CACHE_TYPE=q8_0       # Cache parameters
    OLLAMA_NUM_GPU_LAYERS=10        # For layered models (optional)
    ```

---

## Wiring it up in Elite Intel

Once Ollama is running, head to the **Settings tab** in Elite Intel:
- Leave the **LLM Key** field blank.
- Check **☑ Use** next to the local LLM option for whichever role you want local (commands, queries, or both). Unchecking one routes that prompt type to cloud instead - so you can mix local commands with a cloud query LLM or vice versa.
- Set **LLM Address** to `localhost` (or the IP of your Ollama machine if it's on another PC).
- Set **Command LLM** - handles interpreting your voice commands. `tulu3:8b` works well.
- Set **Query LLM** - handles data analysis. `tulu3:8b` minimum; bigger models give better results.
- Hit **Stop → Start** on the AI tab to apply changes.

----
Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
