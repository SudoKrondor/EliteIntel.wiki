## Local LLM
Private local LLM requires Ollama setup. You can set it up on your gaming PC, or on a second computer that has a GPU.
The minimum required GPU must have 24GB or VRAM and decent speed, at least RTX 3090 class or better.
- Tested LLMs are `tulu3:8b` (12GB GPU required) and `qwen2.5:14b` (24GB GPU required) 
- Prefered LLM is `qwen2.5:32b` if you have a home lab AI dedicated machine. (two 24GB load-balanced GPUs required) 

http://localhost:11434

## 🐧 Linux setup
1) Install Ollama
    ```shell
    curl -fsSL https://ollama.com/install.sh | sh
    ```
2) Once Ollama is installed, pull the model:
    ```shell
    ollama pull qwen2.5:14b
    ```
   or, if your GPU can pull it, use the recommended:
    ```shell
    ollama pull qwen2.5:32b
    ```
   
3) Optional: Tweak the service.
   Open / create a configuration file for Ollama service:
   ```shell
   sudo nano /etc/systemd/system/ollama.service.d/override.conf 
   ```
4) Here is my configuration, you can add your tweaks here if you know what you are doing:
```shell
[Service]
Environment="OLLAMA_MAX_VRAM=18000000000"   # Limit how much VRAM to use. 
Environment="OLLAMA_DEBUG=0"                # optional, for troubleshooting 1 = on, 0 = off
Environment="OLLAMA_NUM_PARALLEL=2"         # runs 2 processes at once, no more
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"     # cashing parameters
# Environment="OLLAMA_NUM_GPU_LAYERS=10"    # For layered models
```
That's it.
NOTE: I have tested the application running on the same machine with the game using qwen2.5:14b. You may want to try qwen2.5:32b if you have a second machine dedicated to run LLM only. Minimum requirement is 14b. Anything less will hallucinate.
If you use other models, let me know which ones work best, chances are many will hallucinate. I found that qwen2.5 specifically works the best.

If you do not have hardware to run the local LLM you have a choice of xAI Grok or Open AI Chat GPT 4. (Grok works better.)

___
## 🪟 MicroSlop Windows setup
1) Install Ollama
    - Go to https://ollama.com/download (it will show the Windows option automatically).
    - Download OllamaSetup.exe and run it.
    - No administrator rights are required.
    - It installs into your user directory (%LOCALAPPDATA%\Programs\Ollama by default) and adds ollama to your PATH.
    - Ollama will start running in the background (you'll see a tray icon) and auto-start on login.

2) Once Ollama is installed, pull the model (open Command Prompt or PowerShell):
```shell
ollama pull qwen2.5:14b
```
or, if your GPU can pull it, use the recommended:
```shell
ollama pull qwen2.5:32b
```

3) Optional: Tweak the configuration.
    - On Windows, these settings are done via user environment variables (no systemd override file).
    - First, quit Ollama completely: right-click the tray icon → Quit (or end the process in Task Manager).
    - Open Settings (Windows 11) or Control Panel (Windows 10) → search for "environment variables".
    - Click Edit environment variables for your account (user variables, not system).
    - Add or edit these variables ONE AT A TIME (click New for each):
```text
OLLAMA_MAX_VRAM=18000000000     # Limit how much VRAM to use.
OLLAMA_DEBUG=0                  # optional, for troubleshooting (1 = on, 0 = off)
OLLAMA_NUM_PARALLEL=2           # runs 2 processes at once, no more
OLLAMA_KV_CACHE_TYPE=q8_0       # caching parameters
OLLAMA_NUM_GPU_LAYERS=10      # For layered models (Optional)
```