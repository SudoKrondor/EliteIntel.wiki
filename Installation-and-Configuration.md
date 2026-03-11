Yo, commander, you've snagged the Elite Intel app from my GitHub, and now you're staring at it like it's a Thargoid artifact. No stress-let's get this beast humming so you can cruise the galaxy with your AI wingman. Here's the lowdown, gamer to gamer.

## Windows 🪟
1. Grab the [👉**installer here**👈](https://github.com/stone-alex/EliteIntel/releases).
2. Download, click - next - next - done 🏁.
   - The installer includes **Whisper STT** (local speech recognition) out of the box. No extra steps.
3. Now the slightly harder part - getting your LLM set up. You've got two options:
   - **Go fully offline** (free, private): See the [**Local LLM guide**](Install-Local-LLM). Requires decent hardware.
   - **Use a cloud LLM** (easier, cheap): See the [**Configure the app**](UI-and-Configuration-Options) guide to grab your API keys.
4. If you want offline Text-to-Speech, see the [**Piper TTS guide**](OffLineVoiceProcessor). (optional - cloud TTS also works great)

---

## Linux 🐧
### Easy Installation. No sudo required!
The easiest way is to grab the installer script directly with curl:

```shell
curl -L -o elite-intel-installer.sh https://raw.githubusercontent.com/stone-alex/EliteIntel/refs/heads/master/distribution/installer.sh
```

Alternatively, download the zip from the [releases page](https://github.com/stone-alex/EliteIntel/releases) - the installer script is inside it.

**Make the script executable and run it:**
```shell
chmod +x elite-intel-installer.sh
./elite-intel-installer.sh
```
App installs to `~/.var/app/elite.intel.app`.

**Install with Whisper STT (recommended):**
```shell
./elite-intel-installer.sh -W
```
This pulls down the files needed for local, offline speech recognition. Once installed, enable it in the app via **Settings tab → Built In Speech Recognition ☑ Use**.

**Install with Piper TTS (offline text-to-speech):**
```shell
./elite-intel-installer.sh -T
```
This also creates a shortcut to start the Piper service. See the [Piper TTS guide](OffLineVoiceProcessor) for more detail.

**Install both at once:**
```shell
./elite-intel-installer.sh -W -T
```

6. 🏁 DONE - [**Configure the app**](UI-and-Configuration-Options)

---

### To Uninstall:
Use the `-d` flag to remove the app. It will prompt you before deleting config and API key data (not recommended to nuke those unless you're done for good).

```shell
bash elite-intel-installer.sh -d
```

---

### Get More Piper Voice Models
Use the `-T` flag again on an existing install - it will ask whether you want a fresh install or just new models:

```shell
bash elite-intel-installer.sh -T
# Do you want to do a fresh install, or download new models? (choose 'y' for install) [y/n]
```

Select `n` to download additional voice models without reinstalling.

---

## Build from Source on Linux 💪
Requires git and Java 21 (or newer). App installs to `~/.var/app/elite.intel.app`. Settings and database land in `~/.local/share/elite-intel/db`.

```shell
#!/usr/bin/env bash
set -euo pipefail

BUILD_DIR="${HOME}/temp"
REPO_DIR="${BUILD_DIR}/EliteIntel"
TARGET_DIR="$HOME/.var/app/elite.intel.app"
DICT_TARGET="${TARGET_DIR}/dictionary"

mkdir -p "${BUILD_DIR}"
cd "${BUILD_DIR}"

rm -rf EliteIntel

git clone --single-branch https://github.com/stone-alex/EliteIntel.git
cd EliteIntel

git fetch --tags

LATEST_TAG=$(git describe --tags --abbrev=0)
echo "=== Checking out latest tag: $LATEST_TAG ==="
git checkout "$LATEST_TAG"

echo "=== Building EliteIntel ($LATEST_TAG) ==="
sh gradlew --no-daemon clean build

echo "=== Extracting and installing ==="
mkdir -p "${TARGET_DIR}" "${DICT_TARGET}"

tar -xf app/build/distributions/app-shadow.tar

cp -v app-shadow/lib/elite_intel.jar "${TARGET_DIR}/"
cp -v dictionary/stt-correction-dictionary.txt "${DICT_TARGET}/"

echo "✓ EliteIntel $LATEST_TAG installed → ${TARGET_DIR}/elite_intel.jar"
echo "✓ run java -jar ${TARGET_DIR}/elite_intel.jar to start the app"
```

After installation: `java -jar ~/.var/app/elite.intel.app/elite_intel.jar`

Re-run the script to update when a new version drops. No parameters needed.

> **Note:** Building from source requires Java 21, Gradle 9 or better, and Gradle Wrapper 8.7 or better.

For offline TTS when building from source, follow the [Piper TTS guide](OffLineVoiceProcessor).

---

## First Run Checklist
Once installed and configured, do this before your first session:
1. Start the app and open the **AI tab**
2. Hit **Recalibrate Audio** - this tunes the audio engine to your room noise, mic, and audio setup. Worth doing every time your hardware changes.
3. Start Services and talk to your new Sidekick. o7

[User Interface / Configuration](UI-and-Configuration-Options)

----
Run into issues? Ping us on Matrix and let's sort it out. Bug reports and pull requests are always welcome! o7, commander!

Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
