Yo, commander, you've snagged the Elite Intel app from my GitHub, and now you're staring at it like it's a Thargoid artifact. No stress-let's get this beast humming so you can cruise the galaxy with your AI wingman. Here's the lowdown, gamer to gamer.

## Windows 🪟
1. Grab the [👉**installer here**👈](https://github.com/stone-alex/EliteIntel/releases).
2. Download, click - next - next - done 🏁.
   - **Whisper STT** (local speech recognition) and **Kokoro TTS** (local text-to-speech) are both included out of the box. No extra steps, no separate services to run.
3. Now the slightly harder part - getting your LLM set up. You've got two options:
   - **Go fully offline** (free, private): See the [**Local LLM guide**](Install-Local-LLM-Windows). Requires decent hardware.
   - **Use a cloud LLM** (easier, cheap): See the [**Configure the app**](UI-and-Configuration-Options) guide to grab your API keys.

---

## Linux 🐧
### Easy Installation. No sudo required!
1. Grab the installer script directly with curl:

```shell
curl -L -o installer.sh https://raw.githubusercontent.com/stone-alex/EliteIntel/refs/heads/master/installers/installer.sh
```

2. Make the script executable and run it:
```shell
chmod +x -installer.sh
./installer.sh
```
App installs to `~/.var/app/elite.intel.app`.
Both **Whisper STT** and **Kokoro TTS** are bundled with the app - no extra installation needed. Enable them in the app via the **Settings tab ☑ Use** checkboxes.

3. Now the slightly harder part - getting your LLM set up. You've got two options:
   - **Go fully offline** (free, private): See the [**Local LLM Linux guide**](Install-Local-LLM-Linux), [**Local LLM Windows guide**](Install-Local-LLM-Windows). Requires decent hardware.
   - **Use a cloud LLM** (easier, cheap): See the [**Configure the app**](UI-and-Configuration-Options) guide to grab your API keys.

🏁 DONE - [**Configure the app**](UI-and-Configuration-Options)

---

### To Uninstall:
Use the `-d` flag to remove the app. It will prompt you before deleting config and API key data (not recommended to nuke those unless you're done for good).

```shell
bash installer.sh -d
```

---

## Build from Source on Linux 💪
Requires git and Java 21 (or newer). App installs to `~/.var/app/elite.intel.app`. Settings and database land in `~/.local/share/elite-intel/db`.

```shell
#!/usr/bin/env bash
set -euo pipefail

BUILD_DIR="${HOME}/temp"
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

echo "=== Installing ==="
mkdir -p "${TARGET_DIR}" "${DICT_TARGET}"

# The fat jar bundles Whisper STT, Kokoro TTS, and all native libs.
# On first run the app extracts platform-appropriate natives into native/sherpa-onnx/
cp -v app/build/libs/elite_intel.jar "${TARGET_DIR}/"
cp -v dictionary/stt-correction-dictionary.txt "${DICT_TARGET}/"

echo "✓ EliteIntel $LATEST_TAG installed → ${TARGET_DIR}/elite_intel.jar"
```

**To run**, the JVM needs to find the sherpa-onnx native libs that the app extracts on first launch. The installer creates a small launcher script that handles this automatically. To run manually:

```shell
# On first run, the app extracts natives to native/sherpa-onnx/ next to the jar.
# Subsequent launches can use this one-liner:
cd ~/.var/app/elite.intel.app
LD_LIBRARY_PATH="$PWD/native/sherpa-onnx:$LD_LIBRARY_PATH" \
  java -Djava.library.path=native/sherpa-onnx -jar elite_intel.jar
```

Re-run the build script to update when a new version drops. No parameters needed.

> **Note:** Building from source requires Java 21, Gradle 9 or better, and Gradle Wrapper 8.7 or better.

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
