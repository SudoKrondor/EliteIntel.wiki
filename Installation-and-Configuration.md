Yo, commander, you've snagged the Elite Intel app from my GitHub, and now you're staring at it like it's a Thargoid artifact. No stress-let's get this beast humming so you can cruise the galaxy with your AI wingman. Here's the lowdown, gamer to gamer.

## Windows 🪟
1. Grab the [👉**installer here**👈](https://github.com/stone-alex/EliteIntel/releases).
2. Download, click - next - next - done 🏁.
   - **Parakeet STT** (local speech recognition) and **Kokoro TTS** (local text-to-speech) are both included out of the box. No extra steps, no separate services to run.
3. Now the slightly harder part - getting your LLM set up. You've got two options:
   - **Go fully offline** (free, private): See the [**Local LLM guide**](installing-local-llms). Requires decent hardware.
   - **Use a cloud LLM** (easier, cheap): See the [**Configure the app**](UI-and-Configuration-Options) guide to grab your API keys.

---

## Linux 🐧
### Easy Installation. No sudo required!
1. Grab the installer script directly with curl:

```shell
curl -L -o installer.sh https://raw.githubusercontent.com/stone-alex/EliteIntel/refs/heads/master/distribution/installer.sh
```

2. Make the script executable and run it:
```shell
chmod +x -installer.sh
./installer.sh
```
App installs to `~/.var/app/elite.intel.app`.
Both **Parakeet STT** and **Kokoro TTS** are bundled with the app - no extra installation needed. Enable them in the app via the **Settings tab ☑ Use** checkboxes.

3. Now the slightly harder part - getting your LLM set up. You've got two options:
   - **Go fully offline** (free, private): See the [**Local LLM guide**](installing-local-llms). Requires decent hardware!
   - **Use a cloud LLM** (easier, cheap): See the [**Configure the app**](UI-and-Configuration-Options) guide to grab your API keys.

🏁 DONE - [**Configure the app**](UI-and-Configuration-Options)

---

### To Uninstall:
Use the `-d` flag to remove the app. It will prompt you before deleting config and API key data (not recommended to nuke those unless you're done for good).

```shell
bash installer.sh -d
```

---

## First Run Checklist
Check for the Elite Intel icon, it is somewhere in your DE, depending on what DE you are running. It might shove it under Games, or Utilities.
Once installed and configured, do this before your first session:
1. Start the app and open the **Player tab** point to Journal and Bindings dir. the app needs those else there is no data to process. Restart the services, after you navigate to where your game journal and bindings are.
2. Start Services.
3. Hit **Recalibrate Audio** - this tunes the audio engine to your room noise, mic, and audio setup. Worth doing every time your hardware changes. See the oscilloscope readout under the Settings/Audio tab. When you speak it should be green. when you stop - red.

o7 Commander!

----
Run into issues? Ping us on Matrix and let's sort it out. Bug reports and pull requests are always welcome! o7, commander!



Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
