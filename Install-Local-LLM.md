## Local LLM

Running a local LLM keeps everything private, offline, and free (beyond electricity and hardware). It requires [Ollama](https://ollama.com) and a capable GPU.

### Minimum Hardware
To run the game *and* LLM on the **same machine**, you need at minimum an **NVIDIA RTX 3060 with 12 GB VRAM**. That's the floor - it'll run, but don't expect headroom to spare.

### Recommended Models
| Model | VRAM Required  | Notes |
|---|----------------|---|
| `tulu3:8b` | 6 GB           | Works for both command and query LLMs. Minimum viable setup. |
| `qwen2.5:14b` | 24 GB          | Better query quality. RTX 3090 class recommended. |
| `qwen2.5:32b` | 2× 24 GB       | Best results. Dedicated AI machine with load-balanced GPUs. |

> **Tip:** You can point Elite Intel at an Ollama instance running on a **separate PC** on your network. If you have a home lab or a spare box with a good GPU, that's a great option - the game PC doesn't carry the load at all.

---

## 🐧 Linux Setup
(Ollama version example, but you can use any LLM service that supports the [OpenAI API](https://platform.openai.com/docs/models/overview))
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
   Environment="OLLAMA_MAX_VRAM=12000000000" # <-- This is your video ram allocated for LLM. Allocate at least 6GB (12GB in this example.)
   Environment="OLLAMA_DEBUG=0"
   Environment="OLLAMA_NUM_PARALLEL=1"
   Environment="OLLAMA_MAX_LOADED_MODELS=1"
   Environment="OLLAMA_CONTEXT_LENGTH=4096" # note num_ctx in model override this.
   Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
   Nice=10
   IOSchedulingClass=best-effort
   IOSchedulingPriority=5
    ```
### NOTE
The KV cache stores the attention keys and values computed for each token as the model generates a response - it grows with context length and eats a lot of VRAM.
By default the KV cache is stored in f16 (16-bit float). Setting it to q4_0 quantizes it down to 4-bit, which roughly cuts KV cache VRAM usage by ~75%.
The tradeoff: slightly reduced output quality/coherence, especially on long contexts, in exchange for significantly lower VRAM usage. For most conversational use cases the quality difference is barely noticeable.

- f16 - default, full precision
- q8_0 - 8-bit, middle ground
- q4_0 - 4-bit, most aggressive savings

--- 
## Optimize tulu3:8b for gaming on Linux
Optional but recommended if you are using tulu3:8b for both command and query LLMs:
Make a gaming version with optimization.

```shell
nano .config/ollama/tulu3-gaming.modelfile
```
and add this:
```
FROM tulu3:8b

PARAMETER num_ctx 4096
PARAMETER num_predict 1024
PARAMETER temperature 0.7
```

now create a new llm:

``` 
ollama create tulu3-gaming -f .config/ollama/tulu3-gaming.modelfile
sudo systemctl daemon-reload
sudo systemctl restart ollama.service
```
set tulu3-gaming instead of tulu3:8b in the app.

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
    ```shell
   OLLAMA_MAX_VRAM=12000000000 # <-- This is your video ram allocated for LLM. Allocate at least 6GB (12GB in this example.)
   OLLAMA_DEBUG=0
   OLLAMA_NUM_PARALLEL=1
   OLLAMA_MAX_LOADED_MODELS=1
   OLLAMA_CONTEXT_LENGTH=4096  # note num_ctx in model override this.
   OLLAMA_KV_CACHE_TYPE=q8_0
   Nice=10
   IOSchedulingClass=best-effort
   IOSchedulingPriority=5
    ```
### NOTE
The KV cache stores the attention keys and values computed for each token as the model generates a response - it grows with context length and eats a lot of VRAM.
By default the KV cache is stored in f16 (16-bit float). Setting it to q4_0 quantizes it down to 4-bit, which roughly cuts KV cache VRAM usage by ~75%.
The tradeoff: slightly reduced output quality/coherence, especially on long contexts, in exchange for significantly lower VRAM usage. For most conversational use cases the quality difference is barely noticeable.

- f16 - default, full precision
- q8_0 - 8-bit, middle ground
- q4_0 - 4-bit, most aggressive savings
---

## Optimize tulu3:8b for gaming on Windows
Make a custom version of tulu3:8b for gaming:
- Create a new modelfile:
  - File can be anywhere on your drive, call it model.txt or whatever you want.
  - Put this in it:
  
```
FROM tulu3:8b

PARAMETER num_ctx 4096
PARAMETER num_predict 1024
PARAMETER temperature 0.7
```

now in command line terminal make new model:
``` 
ollama create tulu3-gaming -f C:\path\to\model.txt
```
Restart Ollama.
Put `tulu3-gaming:latest` in the app for commands and query LLMs. 

## Wiring it up in Elite Intel

Once Ollama is running, head to the **Settings tab** in Elite Intel:
- Leave the **LLM Key** field blank.
- Check **☑ Use** next to the local LLM option for whichever role you want local (commands, queries, or both). Unchecking one routes that prompt type to cloud instead - so you can mix local commands with a cloud query LLM or vice versa.
- **LLM Address** defaults to `localhost` (`http://localhost:11434/api/chat`) if you are running Ollama on another machine replace 'localhost' with the IP address or hostname of your LLM machine.
- **LLM Port** defaults to `11434` if you are running Ollama on another machine replace '11434' with the port number of your machine.
- **LLM URI** do not forget `/api/chat` at the end if you are using Ollama.
- **LLM Model** defaults to 'tulu3:8b
- Set **Command LLM** - handles interpreting your voice commands. `tulu3:8b` (or your custom `tulu3-gaming:latest`) works well.
- Set **Query LLM** - handles data analysis. `tulu3:8b` (or your custom `tulu3-gaming:latest`) minimum; bigger models give better results.
- Hit **Stop → Start** on the AI tab to apply changes.


## 2 GPS and you want to run ollama on one and game on the other?
Set the environment variable `CUDA_VISIBLE_DEVICES` to the GPU you want to use.
```text
CUDA_VISIBLE_DEVICES=0   # use first GPU
CUDA_VISIBLE_DEVICES=1   # use second GPU
CUDA_VISIBLE_DEVICES=0,1 # use both
```
----
Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
