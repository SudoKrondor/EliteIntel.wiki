# Meet the UI

Once the app's running, you'll see a clean, no-nonsense UI with three tabs: **AI**, **Player**, and **Settings**.

---

### AI Tab
This is the main/default tab.

- **Start / Stop Services** - Toggles the AI stack on/off. Any time you change service settings, stop and restart here - services don't reload automatically.
- **Recalibrate Audio** - Calibrates the app to your room noise level, mic, and audio setup. Do this on first run and any time your hardware changes. Worth it.
- **OBS Overlay** - When ON, the app will display an animated black window. The window will show animated text from what you say to AI, and AI responses. Add that to your OBS as screen capture, add filter "Chroma Key", set color to black, set "Similarity", "Smoothness", and "Key Color Spill reduction" to 0. NOTE if you re-lauch the window, you will have to re-add it to OBS.  
- **Wake Word on/off** - When ON, the app ignores you unless you say "Computer" first. Great for Twitch/YouTube streams or when winged up with others.
- **Detailed log on/off** - Nerd mode on/off.

### Player Tab
- **Commander Name** - If your in-game name is unpronounceable for Text-to-Speech, put something easier here.
- **Title** - Another way the AI will address you. Squadron rank, honorific, whatever floats your ship.
- **Session Theme** - Something short like "Hunting Pirates" or "Deep Space Exploration" so the AI gets the session vibe from the start.
- **Journal and Bindings Directory** - On Windows this defaults to the standard location automatically. On Linux, set up symlinks as described in the [installation guide](Installation-and-Configuration).

### Settings Tab
This is where you wire up the services. The app can run **fully offline** using local services, use cloud services, or **mix and match however you like**.

Each local service has its own **☑ Use** checkbox. When checked, the app uses the local service. When unchecked, it falls back to cloud (and will complain in the AI tab console if no key is provided for that service). This means you can, for example, run a local LLM for commands but cloud for queries, or use Whisper locally while routing TTS to Google. Mix freely. Stop and restart services on the AI tab any time you change these.

---

**🧠 LLM (AI Brain)**

*Cloud option:* Enter your API key for xAI, OpenAI, or Anthropic/Claude. You cannot select specific models - the app uses a fixed model per provider:
- **xAI**: `grok-4-1-fast-non-reasoning`
- **OpenAI**: `gpt-4.1-mini` (commands) / `gpt-5.2` (queries)
- **Gemeni Generative Language API** `gemini-2.5-flash` command and queries
- **Anthropic/Claude**: see [cost guide](LLM-Real-Live-Cost) for notes

*Local option:* Leave the key blank, fill in the local LLM fields below, and check **☑ Use** next to the local LLM. See [Local LLM guide (Linux) ](Install-Ollama-Local-LLM-Linux) / [Local LLM guide (Windows) ](Install-Ollama-Local-LLM-Windows).
- **LLM Address** - defaults to `localhost`. Replace with the IP of another PC if Ollama runs on a separate box.
- **Command LLM** - handles voice command interpretation. `tulu3:8b` works well.
- **Query LLM** - handles data analysis. `tulu3:8b` is the minimum; bigger models give better results.

---

**🎤 Speech-to-Text (STT)**

No settings. Full auto. But run the calibration on the main tab.

---

**🔊 Text-to-Speech (TTS)**

*Local option (built-in default):* Check **☑ Use** next to Kokoro TTS. No installation, no extra service to run - Kokoro is bundled with the app. Supports full voice selection and personality system.

*Cloud option:* Enter a Google Cloud key for Google TTS (14 voices, full personality support). Uncheck the box next to Kokoro TTS to use Google TTS instead.  

---

**Lock checkboxes** - Tick these next to each key field to prevent accidental changes. Keep those keys private - the app encrypts and stores them in a local database.

---

## No Hardware for Local Services? No Problem.
Use cloud. Here's how to get the keys.

---

### Choice A) Getting Your xAI API Key (more roguelike)
1. Head to 👉[xAI Console](https://console.x.ai/)👈
2. Sign up or log in.
3. Navigate to the API section and generate a new API key.
4. Add some tokens to your account. ($50 will last a very long time - see [cost breakdown](LLM-Real-Live-Cost).)
5. Paste the key into the **LLM** field and check the lock box.

### Choice B) Getting Your OpenAI API Key (more clinical)
1. Go to 👉[OpenAI Platform](https://platform.openai.com/)👈
2. Sign up or log in.
3. Navigate to the API section and generate a new API key.
4. Paste the key into the **LLM** field and check the lock box.

### Choice C) Getting Your Anthropic/Claude API Key (works well with Friendly or Rogue)
1. Go to 👉[Claude Platform](https://platform.claude.com)👈
2. Sign in with email or Google. **Note: Passwordless login - they'll email you a magic link every time.**
3. Go to **Settings → Billing** and add budget *before* creating a key. A key created on an unfunded account won't work even if you add credits later.
4. Go to **API Keys** and create a key.
5. Paste it into the **LLM** field, check the lock box, and start or restart services on the AI tab.

### Getting Your Google TTS Key (14 hand picked voices)

1. Go to 👉[Google Cloud Console](https://console.cloud.google.com/)👈
2. Sign in or create an account.
3. Create a new project.
4. Enable the **Generative Language API** for LLM and/or **Cloud Text-to-Speech API** for TTS.
5. Go to **Credentials**, create an API key, and copy it.
6. **Important - restrict the key:** Click on the key you just created. On the key detail page, click the **Restrict key** radio button. A dropdown appears - tick the checkbox next to each API you enabled (STT and/or TTS), then hit **Save**.
7. Paste the key into the **Speech to Text** and/or **Text to Speech** fields in the app. Check the lock boxes.

---

## Step-by-Step First-Time Setup

### Step 1: Settings Tab
- Enter your cloud keys, or configure local services and check their **☑ Use** boxes.
- Tick the lock checkboxes next to any keys you've entered.
- Mix and match freely - local for some services, cloud for others. Just make sure the right **☑ Use** boxes reflect what you want.

### Step 2: Player Tab
- **Commander Name**: Alternative name if your callsign is a TTS tongue-twister.
- **Title**: Squadron rank or honorific. Optional.
- **Session Theme**: Short description of your session. Examples: "Exploration and Discovery", "Bounty Hunting", "Trade Run", "Colonisation".
- **Journal and Bindings Directories**: Windows auto-detects. Linux users, see the [Installation guide](Installation-and-Configuration) for symlink setup.

### Step 3: AI Tab
- **Recalibrate Audio**: Do this first, and every time your hardware changes.
- **Start Services**: Fires everything up. Start talking.
- **Streaming Mode**: Prefix commands with "Computer" when streaming or winged up.
- **Voice Input Off**: Kills listening entirely. Toggle back on manually.

---

Your local data lives here:
- **Linux:** `~/.local/share/elite-intel/elite-intel/db/`
- **Windows:** `%APPDATA%\elite-intel\db\`

----
Run into issues? Drop by Matrix and let's sort it out. Bug reports and pull requests always welcome! o7, commander!

Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
