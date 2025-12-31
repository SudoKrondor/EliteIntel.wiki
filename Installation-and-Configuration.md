# Installation and Configuration: Get Your Elite Intel Up and Running

👉[**Download The App Here**](https://github.com/stone-alex/elite-companion/releases) 👈

Yo, commander, you’ve snagged the Elite Intel app from my GitHub, and now you’re staring at it like it’s a Thargoid artifact. No stress—let’s get this beast humming so you can cruise the galaxy with your AI wingman. Here’s the lowdown, gamer to gamer.

## Step 1: Get Java Sorted

This app runs on **Java**, that trusty platform Oracle keeps churning out. 
Stick with **Oracle Java 21**—it’s the latest Long-Term Support (LTS) version, solid as a rock. 
If you don’t have Java yet, grab it from Oracle’s site and install it. Easy.
👉[Download Java Here](https://www.oracle.com/java/technologies/downloads/)👈

To make sure it’s good to go:
## Step 2 Windows 🪟
1. Hold **Windows Key + R** to pop open the Run box.
2. Type `cmd` and hit Enter to open the command line.
3. Type `java -version` and press Enter. You should see something like `java 21.0.7 2025-04-15 LTS`. If not, double-check your install.
4. Unzip the app package from my GitHub into any folder you like.
5. To run the app double-tap the run.bat.
6. DONE - now go to step 3 to procure the API keys (see below) and you are all set!
---
## Step 2 Linux 🐧
1. Install Java 21 or newer. (see your distro's package manager or download from Oracle's site) 
2. Create sim links for the journal and bindings directory:

    ```shell 
        ln -s ed-bindings -> '~/snap/steam/common/.local/share/Steam/steamapps/common/Elite Dangerous/Products/elite-dangerous-odyssey-64/ControlSchemes/'
   ```
   and
   ```shell
        ln -s ed-journal -> '~/snap/steam/common/.local/share/Steam/steamapps/compatdata/359320/pfx/drive_c/users/steamuser/Saved Games/Frontier Developments/Elite Dangerous/'
   ```

    **NOTE: Double check the paths above. Your Steam install path may be different.** To find exact path do something like:
   ```shell 
        find . -type f -name "*Journal*.log"
   ``` 
   this will print out path to the journal files.
   ```shell 
        find . -type f -name "T16000MHOTAS.binds"
   ``` 
   
   this will print out path to where the control bindings are. 

3. Unzip the app package from my GitHub into any folder you like.

4. Run 
    ```shell 
        java -jar elite_intel.jar
    ``` 
    in terminal.
5. DONE proceed to step 3 to procure the API keys (see below) and you are all set!


---
## Step 2 (For Linux Chads 💪)
Build the latest from source:
Require git and Java 21. (or newer)
The app will be installed in `~/.var/app/elite-intel/`.
The settings / database are in `~/.local/share/elite-intel/db`.
```shell
#!/usr/bin/env bash
set -euo pipefail

BUILD_DIR="${HOME}/temp"
REPO_DIR="${BUILD_DIR}/EliteIntel"
TARGET_DIR="$HOME/.var/app/elite-intel"
DICT_TARGET="${TARGET_DIR}/dictionary"

mkdir -p "${BUILD_DIR}"
cd "${BUILD_DIR}"

rm -rf EliteIntel

# Clone and directly checkout the latest tag
git clone --single-branch https://github.com/stone-alex/EliteIntel.git
cd EliteIntel

git fetch --tags

LATEST_TAG=$(git describe --tags --abbrev=0)
echo "=== Checking out latest tag: $LATEST_TAG ==="
git checkout "$LATEST_TAG"

echo "=== Building EliteIntel ($LATEST_TAG) ==="
sh gradlew --no-daemon clean build   # note: ./gradlew if executable bit is set, else sh gradlew

echo "=== Extracting and installing ==="
mkdir -p "${TARGET_DIR}" "${DICT_TARGET}"

tar -xf app/build/distributions/app-shadow.tar

cp -v app-shadow/lib/elite_intel.jar "${TARGET_DIR}/"
cp -v dictionary/stt-correction-dictionary.txt "${DICT_TARGET}/"

echo "✓ EliteIntel $LATEST_TAG installed → ${TARGET_DIR}/elite_intel.jar"
echo "✓ run java -jar ${TARGET_DIR}/elite_intel.jar to start the app"


```
After installation use `java -jar ~/.var/app/elite-intel/elite_intel.jar` to run the app.
When new version is released, re-run the script to update the app. No parameters are required.
NOTE: Building from source requires Java 21, Gradle 9 or better and Gradle Wrapper 8.7 or better.




## Step 3: Meet the UI

Once the app’s running, you’ll see a clean, no-nonsense UI with:
- Three text fields for API keys (more on that in a sec).
- Checkboxes labeled “lock” next to them.
- Two buttons: “Save Configuration” and “Start Services.”
- Three more checkboxes: “Show Detailed Log,” “Toggle Streaming Mode,” and “Privacy Mode.”
- A readout screen for logs.

Those three fields? They’re for your **API keys** - one for xAI or OpenAI (the AI brain) and two for Google Cloud (Speech-to-Text and Text-to-Speech). Let’s grab those keys. Yeah, these cloud services cost a bit. Now much? I ran this app like a madman for a month, 14 hours a day, 
and my bill was just under 30 dollars. That’s less than a fancy burger where I’m at. A casual user might end up with about 5$ a month cost.

👉👉👉 NOTE: **The off-line Text to Speech (TTS) is now available. See [Piper TTS](https://github.com/stone-alex/EliteIntel/wiki/OffLineVoiceProcessor) installation instructions.** 👈👈👈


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

## Step 4: Configure the System Tab

Here’s what’s what in the **System** tab:
- **Save Configuration**: Saves your API keys. Make sure those “lock” checkboxes are ticked so you don’t accidentally wipe them. And yo, keep those keys private—don’t share ‘em!
- **Start Services**: Toggles the cloud services on/off. Hit this to get the AI listening.
- **Show Detailed Log**: Check this for extra info in the readout screen. Nerdier logs dump into the `logs` directory—handy if you’re troubleshooting with me.
- **Toggle Streaming Mode**: Stops the AI from reacting unless you say its voice name or prefix commands with “computer.” Perfect for streaming on Twitch or YouTube, or when you’re winged up and don’t want the AI butting in. Say “Turn streaming mode on” or “computer, turn streaming mode off” to flip it. Heads-up: Speech-to-Text still transcribes everything, so the more you yak, the more you pay.
- **Privacy Mode**: Shuts off Speech-to-Text completely. No transcription, no cloud chatter—total silence. You can’t toggle this back on with voice, so uncheck it manually when you’re ready.

## Step 5: Set Up the Player Tab

The **Player** tab’s where you make this app *yours*. Five fields and a button:
- **Alternative Name**: Got an in-game name like xXGalaxySlayerXx42 that’s a tongue-twister? Swap it for something like “Star Lord” so the AI doesn’t choke.
- **Title**: Optional. Toss in your squadron title, and the AI might use it for some extra flair. No title? Leave it blank.
- **Session Theme**: A quick 120-character-or-less vibe check for your session. Think “bounty hunters,” “explorers,” “merchants,” or “bloody pirates.” Keep it short and spicy.
- **Journal and Bindings Directories**: The app auto-finds your game’s journal and bindings files 99.9% of the time. If you’ve got some weird custom setup, point to the right folders here.
- 🐧 On Linux select the linked directories in the previous step.
- **Save Configuration**: Saves your settings.

## Step 6: Fire It Up
Your local data is stored in the local database. The database file is located in:
- Linux: `~/.elite-intel/elite-intel.db`
- Windows: `%APPDATA%\elite-intel\elite-intel.db`


Hit “Start Services,” and the app will ask you to speak into your mic for a quick 10-second calibration. Done? You’re golden. Launch Elite Dangerous, and you’re ready to fly with your AI co-pilot. Mess around, have fun, and keep those controls tight—this thing’s your buddy, not your autopilot. Run into issues? Ping me, and let’s sort it out. o7, commander!
👉[**Discord**](https://discord.gg/3qAqBENsBm).👈
