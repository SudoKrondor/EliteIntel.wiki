
# Meet the UI

Once the app’s running, you’ll see a clean, no-nonsense UI with:
### AI tab.
- Start / Stop service
- Recalibrate Audio (run this to calibrate the app to your room noise level, mic / audio setup)
- Streaming mode on/off. When ON app will ignore you unless you say word "Computer"
- Voice Input on/off. Turns the listening on/off. When Off, App will not hear you at all.

### Player Tab
- Commander name - if your in-game name is unpronounceable for Text to Speech.
- Title - basically another way AI will address you by.
- Session Theme - something short and sweet like "Hunting Pirates" or "Trading Commodies" so AI get's the session vibe.
- Journal and Bindings directory. On MicroSlop Windows it will default to common location, on Linux, make sim-links see [installation instructions](Installation-and-Configuration)
- Optional - share your in game data to the community (EDDN). The app uses community data to help you find things, help others. 

### Settings Tab
- Three text fields for API keys (more on that in a sec). (Cloud LLM - cost money - requires key)
    - leave blank for LLM if you want to use local LLM
    - leave blank for TTS if you want to use local TTS
    - "Locked" check box locks the field to prevent accidental changes.
- Three fields for setting up local LLM (Local LLM free and private - no key)
    - LLM address defaults to localhost, replace with IP of your other PC if you run it separately
    - Command LLM (responsible for figuring out what you say in the mic - 12b might do the trick)
    - Query LLM (responsible for data analysis - 14b bare minimum)
- One field for STT (Speech to Text) at the moment it is required, and only Google STT supported.
- One field for TTS (Text to Speech) also Google, same key as STT
- One field for Local TTS (Piper) leave the TTS key field blanks to use local TTS. Install Piper, see [installation instructions](Installation-and-Configuration).  
- Speech Throttle
    - How fast/slow you want the TTS to vocalize.
- One field for EDSM
    - Optional, use if you have EDSM key and want to share data with the community. Just another way to give back some love. (if you wish)


    
👉👉👉 See [Piper TTS](https://github.com/stone-alex/EliteIntel/wiki/OffLineVoiceProcessor) installation instructions for off-line Text To Speech 👈👈👈

## Local LLM
Private local LLM requires Ollama setup. You can set it up on your gaming PC, or on a second computer that has a GPU. 
The minimum required GPU must have 24GB or VRAM and decent speed, at least RTX 3090 class or better.
Tested LLM is `qwen2.5:14b`
http://localhost:11434

## Linux setup
1) Install Ollama
    ```shell
    curl -fsSL https://ollama.com/install.sh | sh
    ```
2) Once Ollama is installed, pull the model:
    ```shell
    ollama pull qwen2.5:14b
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
## MicroSlop Windows setup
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


## Local TTS
See [Off Line Text To Speech installation guide](OffLineVoiceProcessor)

___

## No hardware to run local LLM? No problem.
___
### Choice A) Getting Your OpenAI API Key (more clinical)
Alternatively, you can use OpenAI for the AI brainpower. Here’s how to set it up:
1. Go to **https://platform.openai.com/**. 👉[OpenAI Platform](https://platform.openai.com/)👈
2. Sign up or log in to your OpenAI account.
3. Navigate to the API section and generate a new API key.
4. Ensure your account is authorized to use the **gpt-4.1-mini** model.
5. Copy the key and paste it into the **LLM** field in the app’s UI.
6. Check the “lock” box next to it to secure it.


### Choice B) Getting Your xAI API Key (more roguelike)
To hook up Elite Intel with xAI brainpower, you need an xAI API key. Here’s how:
1. Head to **https://x.ai/api**. 👉[xAI Console](https://console.x.ai/)👈
2. Sign up or log in to your xAI account.
3. Navigate to the API section and generate a new API key.
4. Add tokens to your account. ($50 worth of tokens will last you for a nice long time)
5. Copy that key and paste it into the **LLM** field in the app’s UI.
6. Check the “lock” box next to it to keep it safe.


### Getting Your Google STT and TTS Keys
For voice magic (Speech-to-Text and Text-to-Speech), you need Google Cloud key. One key can work for both. Here’s the deal:
1. Go to **https://cloud.google.com**. 👉[Google Cloud Console](https://console.cloud.google.com/)👈
2. Sign in or create a Google Cloud account
3. Create a new project in the Google Cloud Console.
4. Enable the **Cloud Speech-to-Text API** and **Cloud Text-to-Speech API** for your project.
5. Go to the “Credentials” section, create an API key, and copy it.
6. Paste the key into the **Speech to Text** and **Text to Speech** fields in the app’s UI.
7. Check the “lock” boxes to secure them.

## Step 1: Configure the Settings Tab

Here’s what’s what in the **Settings** tab:
- **Enter your keys**. If you are using Piper TTS, leave the TTS key field blank.
- **Save Configuration**: Saves your API keys. Make sure those “lock” checkboxes are ticked so you don’t accidentally wipe them. And yo, keep those keys private—don’t share ‘em! The app encrypts your keys and stores them inside local database.


## Step 2: Set Up the Player Tab
- **Commander Name**: this is an alternative name for the AI to refer to you, if your in-game name is a tongue-twister.
- **Title**: Optional field, if you are in a squadron, and you guys have in-squad titles. This is another way for the AI to refer to you.
- **Session Theme**: A short descdription for AI to understand what you are doing this session. Example: "Exploration and Discovery", or "Bounty Hunting", or "Pirating" or "Colonisation", or "Trade" etc.
- **Journal and Bindings Directories**: On Windows, most likely the app will detect your journal and bindings folders automatically. On Linux, you need to select the linked directories as indicated in [Installation](Installation-and-Configuration) guide.


## Step 3: AI Tab
- **Start Services**: Toggles the cloud services on/off. Hit this to get the AI listening.
- **Toggle Streaming Mode**: Stops the AI from reacting unless you say its voice name or prefix commands with “computer.” Perfect for streaming on Twitch or YouTube, or when you’re winged up and don’t want the AI butting in. Say “Turn streaming mode on” or “computer, turn streaming mode off” to flip it. Heads-up: Speech-to-Text still transcribes everything, so the more you yak, the more you pay.
- **Privacy Mode**: Shuts off Speech-to-Text completely. No transcription, no cloud chatter—total silence. You can’t toggle this back on with voice, so uncheck it manually when you’re ready.


Your local data is stored in the local database. The database file is located in:
- Linux: `~/.local/share/elite-intel/elite-intel/db/`
- Windows: `%APPDATA%\elite-intel\db\`
 

Run into issues? Ping me, and let’s sort it out. o7, commander!
👉[**Discord**](https://discord.gg/3qAqBENsBm).👈
