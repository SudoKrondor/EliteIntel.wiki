Yo, commander, you’ve snagged the Elite Intel app from my GitHub, and now you’re staring at it like it’s a Thargoid artifact. No stress—let’s get this beast humming so you can cruise the galaxy with your AI wingman. Here’s the lowdown, gamer to gamer.

## Windows 🪟
This app runs on **Java**, that trusty platform Oracle keeps churning out. 
Stick with **Oracle Java 21**—it’s the latest Long-Term Support (LTS) version, solid as a rock. 
If you don’t have Java yet, grab it from Oracle’s site and install it. Easy.

👉[**Download Java Here**](https://www.oracle.com/java/technologies/downloads/)👈


To make sure it’s good to go:
1. Hold **Windows Key + R** to pop open the Run box.
2. Type `cmd` and hit Enter to open the command line.
3. Type `java -version` and press Enter. You should see something like `java 21.0.7 2025-04-15 LTS`. If not, double-check your install. 
4. 👉[**Download The App Here**](https://github.com/stone-alex/elite-companion/releases) 👈
5. Unzip the app package from my GitHub into any folder you like.
6. To run the app double-tap the run.bat.
7. 🏁 DONE - [**Configure the app**](UI-and-Configuration-Options)
---

## Linux 🐧
### Easy Installation courtesy of [hrHVN](https://github.com/hrHVN). No sudo required!
1. Download the installer script from my GitHub. 
    ```shell 
        curl -L -o elite-intel-installer.sh https://raw.githubusercontent.com/stone-alex/EliteIntel/master/linux/installer.sh
    ```

2. Make the script executable. 
   ```shell
    chmod +x elite-intel-installer.sh
   ```
   
3. Run the installer script. 
   ```shell
    ./elite-intel-installer.sh
   ``` 
   app is installed in `~/.var/app/elite.intel.app`
   
4. 🏁 DONE - [**Configure the app**](UI-and-Configuration-Options)


---
### To Update: 
```shell
 bash elite-intel-installer.sh -u
 ```

### To Uninstall:
You can **Delete** the app using this script, with the flag `-d`.
This will primarily remove the installation folder and prompt you for confirmation to delete **ALL** the files, which is not recommended due to the secure storage of API-KEYS, and other profile data.

Example: 
```shell
bash elite-intel-installer.sh -d
```

---
## Install Piper-TTS (offline text to speech)
You can use the script to get assisted installation of Piper-TTS with the flag `-T`.
```shell
 bash elite-intel-installer.sh -T
```
It is presumed that you have `Python3` installed beforehand, most Linux distros come preinstalled with python, but nonetheless.

### Get more piper models
This mode can also be used to download new voice models. The script will ask you what your initial intention is.
Example: 
```shell 
bash elite-intel-installer.sh -T
Do you want to do a fresh install, or download new models? (choose 'y' for install) [y/n]
```

Select `n` to download new models, otherwise you wil begin an installation process for Piper-TTS.

----



## (For Linux Chads 💪)
Build the latest from source:
Require git and Java 21. (or newer)
The app will be installed in `~/.var/app/elite.intel.app`.
The settings / database are in `~/.local/share/elite-intel/db`.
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
After installation use `java -jar ~/.var/app/elite.intel.app/elite_intel.jar` to run the app.
When a new version is released, re-run the script to update the app. No parameters are required.
NOTE: Building from source requires Java 21, Gradle 9 or better and Gradle Wrapper 8.7 or better.

For manual installation of the offline Text To Speech (TTS) you will need to [Install Piper-TTS](OffLineVoiceProcessor).

[User Interface / Configuration](UI-and-Configuration-Options)



Run into issues? Ping me, and let’s sort it out. o7, commander!
👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈

👉[~~Discord~~ - deprecated❗](https://discord.gg/3qAqBENsBm).👈

