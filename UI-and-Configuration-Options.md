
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

### Settings Tab
You can run the app completely OFF LINE using local services. But if you want to use Cloud services. 
The first three fields there for the keys. (More on how to get keys below).
Cloud services cost money and are charged based on usage, but off-load processing from your computer

- Three text fields for API keys. 
    - 🧠 Enter LLM Key or leave blank if you are using local LLM. Supported cloud services are Anthropic/Claude, xAI/Grok and Open AI/ChatGPT
    - 🎤 Enter Google Key for Cloud STT or leave blank for STT if you want to use built in Speech To Text.
    - 🔊 Enter Google Key for TTS or leave blank for TTS if you want to use local [Piper TTS](OffLineVoiceProcessor).
    - "Locked" check box locks the field to prevent accidental changes.

- Four fields for setting up local LLM (Local LLM free and private - no key)
    - [Install local LLM](Install-Local-LLM)  
    - LLM address defaults to localhost, replace with IP of your other PC if you run it separately
    - Command LLM (responsible for figuring out what you say in the mic - 8b might do the trick)
    - Query LLM (responsible for data analysis - 14b bare minimum)
    - [Piper TTS](OffLineVoiceProcessor) a local Text To Speech, defaults to http://localhost:5000/ 


### 🧠 Local LLM
👉👉👉 See [Local LLM](Install-Local-LLM) installation instructions for offline LLM 👈👈👈

### 🎤 Local STT 
Comes packaged with the installer. No additional configuration is needed.

### 🔊 Local TTS    
👉👉👉 See [Piper TTS](https://github.com/stone-alex/EliteIntel/wiki/OffLineVoiceProcessor) installation instructions for offline Text To Speech 👈👈👈

 

___

## No hardware to run local LLM/STT/TTS? No problem. 
Use Cloud services. Here is how to get the keys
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


### Choice C) Getting Your Cloude API Key (works best with friendly or rogue)
To use Anthropics Claude LLM:
1. Go to **https://platform.claude.com** 👉[Claude Platform](https://platform.claude.com)👈
2. Sign in with Email or Google account. 
   **NOTE: This is a passwordless login. they will send you a secret login link via email every time.**
   
3. Navigate to Settings | Billing. Put some budget on the account BEFORE you make key. 👈 that is important! The key will not work if you make it on un-budgeted account and add funds later.
4. Normally there will be a prompt to make a key when you put your first budget in. If:
5. Go to API Keys. and make a key. 
6. Enter the key in the UI, check the "lock" and start or re-start services.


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
- **Session Theme**: A short description for AI to understand what you are doing this session. Example: "Exploration and Discovery", or "Bounty Hunting", or "Pirating" or "Colonisation", or "Trade" etc.
- **Journal and Bindings Directories**: On Windows, most likely the app will detect your journal and bindings folders automatically. On Linux, you need to select the linked directories as indicated in [Installation](Installation-and-Configuration) guide.


## Step 3: AI Tab
- **Start Services**: Toggles the cloud services on/off. Hit this to get the AI listening.
- **Toggle Streaming Mode**: Stops the AI from reacting unless you say its voice name or prefix commands with “computer.” Perfect for streaming on Twitch or YouTube, or when you’re winged up and don’t want the AI butting in. Say “Turn streaming mode on” or “computer, turn streaming mode off” to flip it. Heads-up: Speech-to-Text still transcribes everything, so the more you yak, the more you pay.
- **Privacy Mode**: Shuts off Speech-to-Text completely. No transcription, no cloud chatter—total silence. You can’t toggle this back on with voice, so uncheck it manually when you’re ready.


Your local data is stored in the local database. The database file is located in:
- Linux: `~/.local/share/elite-intel/elite-intel/db/`
- Windows: `%APPDATA%\elite-intel\db\`
 

----
Run into issues? Ping me, and let’s sort it out. o7, commander!

Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈