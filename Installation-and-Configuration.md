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

[User Interface / Configuration](UI-and-Configuration-Options.md)

Run into issues? Ping me, and let’s sort it out. o7, commander!
👉[**Discord**](https://discord.gg/3qAqBENsBm).👈
