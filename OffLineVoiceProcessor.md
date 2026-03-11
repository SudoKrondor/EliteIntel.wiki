# Piper TTS – Local, Offline Text-to-Speech for Elite Intel

Elite Intel uses [**Piper**](https://github.com/rhasspy/piper) for fast, fully-offline text-to-speech.  
**No API keys, no Google - just pure local voice running on your own machine.**

When Piper is running and no Google TTS key is configured, Elite Intel uses it automatically. Voice switching and personality features are more limited than with Google TTS, defaulting to Professional / Federation cadence, but it's completely free and private.

---

## 🐧 Linux

### Via the Installer (recommended)
Run the installer with the `-T` flag:
```shell
bash elite-intel-installer.sh -T
```
The script handles the Python venv, Piper install, and model download, and creates a shortcut to start the service.

To download additional voice models later, run the same command and choose `n` when asked:
```shell
bash elite-intel-installer.sh -T
# Do you want to do a fresh install, or download new models? (choose 'y' for install) [y/n]
```
Select `n` to grab new models without reinstalling.

### Manual Install
Requires Python 3 (most Linux distros ship with it).

```shell
# Replace with whatever directory you want
sudo mkdir -p /opt/piper-tts
cd /opt/piper-tts

# Set up virtual environment and install Piper
python3 -m venv .
source bin/activate
pip install --upgrade pip
pip install piper-tts[http]

# Download voice models - Amy (female) and Joe (male)
wget -O en_US-amy-medium.onnx \
  https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/amy/medium/en_US-amy-medium.onnx
wget -O en_US-amy-medium.onnx.json \
  https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/amy/medium/en_US-amy-medium.onnx.json

wget -O en_US-joe-medium.onnx \
  https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/joe/medium/en_US-joe-medium.onnx
wget -O en_US-joe-medium.onnx.json \
  https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/joe/medium/en_US-joe-medium.onnx.json
```

**Start the Piper HTTP server** (inside the virtual env):
```shell
python3 -m piper.http_server -m en_US-amy-medium.onnx
```
Server listens on port **5000**.

**Test it:**
```shell
curl -X POST -H 'Content-Type: application/json' \
  -d '{ "text": "This is a test." }' \
  -o test.wav localhost:5000
aplay test.wav
```

---

## 🪟 Windows

1. **Download the latest Windows build:**  
   👉 https://github.com/rhasspy/piper/releases/latest 👈  
   Pick the right package for your hardware:
   - `piper_windows_amd64.zip` - CPU only (works everywhere)
   - `piper_windows_amd64_cuda.zip` - NVIDIA GPU (fastest)
   - `piper_windows_amd64_directml.zip` - AMD / Intel GPU

2. **Extract** the zip anywhere (e.g. `C:\Piper\`).

3. **Get a voice model** - put the `.onnx` and `.onnx.json` files in the same folder as `piper.exe`.  
   Recommended starter: `en_US-amy-medium.onnx`  
   👉[Browse all voices here](https://huggingface.co/rhasspy/piper-voices/tree/main/en)👈

4. **Start the HTTP server:**
   ```cmd
   piper.exe --model en_US-amy-medium.onnx --port 5000
   ```

---

## Wiring it Up in Elite Intel

In the **Settings tab**:
- Leave the **TTS Key** field blank.
- Check **☑ Use** next to the Piper TTS option. When unchecked, the app will attempt to use Google TTS (and complain if no key is set).
- Piper TTS address defaults to `http://localhost:5000/` - leave as-is unless Piper runs on another machine.
- Hit **Stop → Start** on the AI tab to apply changes.

---

## Notes
- Personality and voice-switching features are not available with Piper TTS. The app defaults to **Professional / Federation** cadence.
- Piper needs to be running *before* you start Elite Intel services, or after a restart.
- 👉[Download more voices here](https://huggingface.co/rhasspy/piper-voices/tree/main/en)👈

----
Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
