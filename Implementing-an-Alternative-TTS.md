# Implementing an Alternative TTS: From Clueless to Elite

Welcome, *Clueless Coder*! You’re about to forge the voice of the Elite Intel companion app, turning raw text into synthesized speech smoother than a starport anouncement. This guide will rocket you from a rookie *Clueless Coder* to a battle-hardened *Elite Programmer*. Strap in, commander, and let’s make the galaxy sing!



## Before You Begin: Rules for the Clueless

You’re diving into the audio nebula, so let’s plot the nav chart. The Elite Intel app is modular, and your TTS module must dock like a perfectly aligned Hauler. Here’s the mission brief:

- **High-quality voices only.** Choose a TTS provider with voices that sound human, not like a 3300s distress beacon. If it’s as robotic as Microsoft Narrator, it’s an instant self-destruct.
- **No platform-specific nonsense.** No JNI, no Java-to-Python wrappers, no unsigned DLLs. Keep it pure Java, as clean as a freshly painted Cutter.
- **DRY is your credo.** *Don’t Repeat Yourself*. Rrepetitive code is like Thargoid beacon broadcasting the same signal on repeat. Refactor it.
- **Single Responsibility Principle (SRP).** Your module converts text to high-quality speech. That’s it. Don’t try scanning wakes and hauling cargo at the same time.
- **Dependencies in `app/build.gradle`.** Add libraries in the *app/* module’s `build.gradle`, not the project root. Use public repos—no stashing sketchy libs in your cargo hold.
- **Singleton pattern, no constructor injections.** Your module must stand alone, like a Mandalay in the deep-black. No dependency smuggling across the codebase.
- **Dynamic loading via API key.** Your module gets loaded by `ApiFactory` and `KeyDetector` based on its API key format. Implement `MyTTSImpl.getInstance()`—no parameters, no fuss.
- **Event-driven architecture.** Subscribe to the event bus to catch `VoiceProcessEvent` from the app or LLM. React faster than dodging a Thargoid interceptor.

Follow these rules, and you’ll boost from *Clueless* to *Mostly Clueless* quicker than a Viper in supercruise.



## Step 1: Setting Up Your Module

Congratulations, commander—you’re now *Mostly Clueless*! Your next mission is to implement the `MouthInterface` and `VoiceProvider<T>` contracts. The `MouthInterface` requires four methods: two for thread control, one to interrupt narration, and one to listen for `VoiceProcessEvent`.

```java
public interface MouthInterface {
    void start();
    void stop();
    void interruptAndClear();
    /**
     * Register with EventBusManager.register(this) in the constructor for singleton classes.
     */
    @Subscribe void onVoiceProcessEvent(VoiceProcessEvent event);
}
```

Here’s how to wire it up. First, declare your tools:

```java
private final BlockingQueue<VoiceRequest> voiceQueue;
private Thread processingThread;
private volatile boolean running;
private final AtomicBoolean interruptRequested = new AtomicBoolean(false);
private final AtomicReference<SourceDataLine> currentLine = new AtomicReference<>();
private final YourTTSVoiceProvider myVoiceProvider;
```

- `BlockingQueue`: Queues voice requests, like cargo waiting at a starport. (more on VoiceRequest later)
- `Thread`: Runs the voice processing loop, your engine in the void.
- `volatile boolean running`: Signals when to keep the thrusters on or shut down.
- `AtomicBoolean interruptRequested`: Flags interruptions, as precise as a pulse laser.
- `AtomicReference<SourceDataLine>`: Holds the current audio playback line.
- `YourTTSVoiceProvider`: Maps your TTS voices to the app’s `AiVoices` enum.


Craft a singleton constructor:

```java
private static final MyTTSImpl INSTANCE = new MyTTSImpl();

public static MyTTSImpl getInstance() {
    return INSTANCE;
}

private MyTTSImpl() {
    EventBusManager.register(this); // Subscribe to the event bus
    this.voiceQueue = new LinkedBlockingQueue<>(); // Queue for voice requests
    myVoiceProvider = YourTTSVoiceProvider.getInstance(); // Voice provider singleton
}
```

What’s `YourTTSVoiceProvider`? It’s your starmap, mapping your TTS provider’s voices to the app’s `AiVoices` enum to support multiple AI personalities. You need 14 high-quality voices to match the vibe:

- **Brits**: Anna, Betty, Charles, Karen, Mary, Olivia—proper, tea-and-crumpets cadence.
- **Aussie**: James—g’day, mate, with a laid-back drawl.
- **Americans**: Emma, Jake, Jennifer, Joseph, Michael, Rachel, Steve—bold, star-spangled swagger.

Dig through your TTS provider’s docs, try how the voices sound pick the best you can and map these to `AiVoices`. Check `GoogleVoiceProvider` in the repo for inspiration—it’s a singleton mapping voices to the enum.

The `VoiceProvider` interface uses generics:

```java
package elite.intel.ai.mouth;
public interface VoiceProvider<T> {
    AiVoices getUserSelectedVoice();
    AiVoices getRandomVoice();
    double getSpeechRate(String voiceName);
    T getVoiceParams(String voiceName);
}
```

If generics feel like deciphering Thargoid signals, here’s the deal: `T` is a placeholder for your TTS provider’s voice parameters. For example, Google TTS uses `VoiceSelectionParams`:

```java
public class YourTTSVoiceProvider implements VoiceProvider<YourTTSVoiceParams> {
    @Override
    public YourTTSVoiceParams getVoiceParams(String voiceName) {
        // Map voiceName to your TTS provider’s params
    }
}
```

Mine your TTS provider’s docs like an asteroid field to find the equivalent. Here’s how to handle voice selection:

```java
@Override
public AiVoices getUserSelectedVoice() {
    AiVoices aiVoice = SystemSession.getInstance().getAIVoice();
    return aiVoice != null ? aiVoice : AiVoices.JENNIFER; // Default to Jennifer
}

@Override
public AiVoices getRandomVoice() {
    AiVoices currentAiVoice = SystemSession.getInstance().getAIVoice();
    AiVoices[] availableVoices = Arrays.stream(AiVoices.values())
            .filter(voice -> !voice.getName().equals(currentAiVoice.getName()))
            .toArray(AiVoices[]::new);
    return availableVoices.length > 0 ? availableVoices[new Random().nextInt(availableVoices.length)] : AiVoices.JENNIFER;
}
```

Handle events cleanly:

```java
@Subscribe
@Override
public void onVoiceProcessEvent(VoiceProcessEvent event) {
    log.debug("Received VoiceProcessEvent: text='{}', useRandom={}", event.getText(), event.isUseRandom());
    if (event.isUseRandom()) {
        speak(event.getText(), myVoiceProvider.getRandomVoice());
    } else {
        speak(event.getText(), myVoiceProvider.getUserSelectedVoice());
    }
}
```

No messy if/else chains—keep it cleaner than a Clipper’s cockpit. Got this wired? You’re promoted from *Mostly Clueless* to *Competent*!




## Step 2: Implementing the Thread

As a *Competent* programmer, your next mission is to implement `start()`, `stop()`, and `interruptAndClear()`. These control the voice processing thread and handle interruptions when a commander speaks into the mic.

Here’s `start()`:

```java
@Override
public synchronized void start() {
    if (processingThread != null && processingThread.isAlive()) {
        log.warn("VoiceGenerator already running");
        return;
    }

    try {
        String apiKey = SystemSession.getInstance().getTtsApiKey();
        if (apiKey == null || apiKey.trim().isEmpty()) {
            return;
        }

        // Initialize your TTS client with apiKey
        // Example: textToSpeechClient = new YourTTSClient(apiKey);
        log.info("TextToSpeechClient initialized");
    } catch (Exception e) {
        log.error("Failed to initialize TextToSpeechClient: {}", e.getMessage(), e);
        throw new RuntimeException("TTS initialization failed", e);
    }

    running = true;
    processingThread = new Thread(this::processVoiceQueue, "VoiceGeneratorThread");
    processingThread.start();
    log.info("VoiceGenerator started");
}
```

The `processVoiceQueue()` method (detailed later) is where text becomes speech. Now, implement `stop()`:

```java
@Override
public synchronized void stop() {
    if (processingThread == null || !processingThread.isAlive()) {
        log.warn("VoiceGenerator not running");
        return;
    }

    running = false;
    interruptAndClear();
    processingThread.interrupt();
    try {
        processingThread.join(5000); // Wait for final audio to finish
        log.info("VoiceGenerator stopped");
    } catch (InterruptedException e) {
        log.error("Interrupted while stopping VoiceGenerator", e);
        Thread.currentThread().interrupt();
    }

    try {
        if (textToSpeechClient != null) {
            textToSpeechClient.close(); // Close per your TTS docs
            log.info("TextToSpeechClient closed");
        }
    } catch (Exception e) {
        log.error("Failed to close TextToSpeechClient", e);
    }

    processingThread = null;
    textToSpeechClient = null;
}
```

Handle interruptions with `TTSInterruptEvent` and `interruptAndClear()`:

```java
@Subscribe
public void onInterruptEvent(TTSInterruptEvent event) {
    interruptAndClear();
}

@Override
public synchronized void interruptAndClear() {
    voiceQueue.clear(); // Clear pending requests
    interruptRequested.set(true); // Flag interruption
    SourceDataLine line = currentLine.get();
    if (line != null) {
        line.stop();
        line.close();
        currentLine.set(null);
    }
    interruptRequested.set(false); // Reset for new vocalizations
    log.info("TTS interrupted, queue cleared, thread alive={}", processingThread != null && processingThread.isAlive());
    if (processingThread == null || !processingThread.isAlive()) {
        log.warn("Processing thread stopped unexpectedly, restarting");
        start();
    }
}
```

Wire your implementation into `ApiFactory` and test thread start, stop, and interrupt. If it runs smoother than a Krait Mk II, you’re promoted from *Competent* to *Experienced*!





## Step 3: Implementing Voice Processing

Now, *Experienced* commander, tackle `processVoiceQueue()` to earn your *Professional* rank. Start with a `VoiceRequest` record:

```java
private record VoiceRequest(String text, String voiceName, double speechRate) {}
```

Queue requests like so:

```java
private void speak(String text, AiVoices aiVoice) {
    if (text == null || text.isEmpty()) {
        return;
    }
    try {
        voiceQueue.put(new VoiceRequest(text, aiVoice.getName(), aiVoice.getSpeechRate()));
        log.debug("Added VoiceRequest: text='{}', voice='{}'", text, aiVoice.getName());
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        log.error("Interrupted adding voice request", e);
    }
}
```

Process the queue:

```java
private void processVoiceQueue() {
    while (running) {
        try {
            log.trace("Polling voice queue, size={}, interruptRequested={}", voiceQueue.size(), interruptRequested.get());
            VoiceRequest request = voiceQueue.poll(1, TimeUnit.SECONDS);
            if (request == null) {
                if (Thread.currentThread().isInterrupted() || !running) {
                    log.info("Shutting down vocalization");
                    return;
                }
                continue;
            }
            processVoiceRequest(request.text(), request.voiceName(), request.speechRate());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            log.info("Vocalization interrupted, shutting down");
            return;
        } catch (Exception e) {
            log.error("Voice processor error: {}", e.getMessage(), e);
        }
    }
}
```

Now, implement `processVoiceRequest()` using Java audio. Here’s the breakdown:

```java
private void processVoiceRequest(String text, String voiceName, double speechRate) {
    if (text == null || text.isEmpty()) {
        return;
    }
    log.debug("Processing VoiceRequest: text='{}', voice='{}'", text, voiceName);

    try {
        if (textToSpeechClient == null) {
            log.error("TextToSpeechClient null, restarting");
            synchronized (this) {
                start();
            }
            if (textToSpeechClient == null) {
                log.error("Failed to reinitialize TextToSpeechClient");
                return;
            }
        }

        YourTTSVoiceParams voice = myVoiceProvider.getVoiceParams(voiceName);
        if (voice == null) {
            log.warn("No voice for {}, defaulting to Jennifer", voiceName);
            voice = myVoiceProvider.getVoiceParams(AiVoices.JENNIFER.getName());
        }

        if (interruptRequested.get()) {
            log.debug("Request interrupted before synthesis: {}", text);
            return;
        }

        YourTTSConfig config = YourTTSConfig.newBuilder()
                .setAudioEncoding(AudioEncoding.LINEAR16) // Use LINEAR16 for clean PCM
                .setSpeakingRate(speechRate) // Adjust per voice
                .setVolumeGainDb(-3.0) // Prevent clipping
                .build();

        YourTTSResponse response = textToSpeechClient.synthesizeSpeech(text, voice, config);
        byte[] audioData = response.getAudioContent().toByteArray();
```

Configure the audio line:

```java
        // Define PCM audio format: 24kHz, 16-bit, mono, signed, little-endian
        AudioFormat format = new AudioFormat(24000, 16, 1, true, false);
        DataLine.Info info = new DataLine.Info(SourceDataLine.class, format);
        // Buffer for 100ms of audio: 2 bytes/frame * 24000 frames/sec / 10
        int bufferBytes = (int) (format.getFrameSize() * format.getSampleRate() / 10);
        // Silence buffer for 20ms: 24000 frames/sec / 50
        int silenceFrames = (int) (format.getSampleRate() / 50);
        byte[] silenceBuffer = new byte[silenceFrames * format.getFrameSize()];
        currentLine.set(null);
```

Play the audio:

```java
        try (SourceDataLine line = (SourceDataLine) AudioSystem.getLine(info)) {
            line.open(format, bufferBytes);
            currentLine.set(line);
            line.write(silenceBuffer, 0, silenceBuffer.length); // Prime to avoid pops
            line.start();
            for (int i = 0; i < audioData.length; i += bufferBytes) {
                if (interruptRequested.get()) {
                    log.debug("Playback interrupted: {}", text);
                    break;
                }
                int len = Math.min(bufferBytes, audioData.length - i);
                line.write(audioData, i, len);
            }
            if (interruptRequested.get()) {
                line.flush();
            } else {
                line.drain();
            }
            log.debug("Audio playback completed");
        } catch (LineUnavailableException e) {
            log.error("Audio device unavailable: {}", e.getMessage(), e);
            try {
                SourceDataLine retryLine = (SourceDataLine) AudioSystem.getLine(info);
                retryLine.open(format, bufferBytes);
                currentLine.set(retryLine);
                retryLine.write(silenceBuffer, 0, silenceBuffer.length);
                retryLine.start();
                for (int i = 0; i < audioData.length; i += bufferBytes) {
                    if (interruptRequested.get()) {
                        log.debug("Playback interrupted on retry: {}", text);
                        break;
                    }
                    int len = Math.min(bufferBytes, audioData.length - i);
                    retryLine.write(audioData, i, len);
                }
                if (interruptRequested.get()) {
                    retryLine.flush();
                } else {
                    retryLine.drain();
                }
                retryLine.close();
                log.info("Audio playback retried successfully");
            } catch (LineUnavailableException retryEx) {
                log.error("Retry failed: {}", retryEx.getMessage(), retryEx);
            }
        }
    } catch (Exception e) {
        log.error("Text-to-speech error: {}", e.getMessage(), e);
    } finally {
        currentLine.set(null);
        interruptRequested.set(false);
    }
}
```

Here’s what’s happening:

- **AudioFormat**: Defines PCM audio (24kHz, 16-bit, mono, signed, little-endian). Each sample is 2 bytes, so frame size is 2 bytes for mono.
- **DataLine.Info**: Requests a `SourceDataLine` for playback with the specified format.
- **bufferBytes**: Sets a 100ms buffer (2 * 24000 / 10 = 4800 bytes) for smooth playback.
- **silenceBuffer**: A 20ms silence buffer (24000 / 50 * 2 = 960 bytes) primes the audio device to avoid pops.
- **currentLine.set(null)**: Clears old line references to prevent stale data.

If the audio plays smoothly, you’re promoted from *Experienced* to *Professional*!





## Step 4: Cleaning Audio for Playback

As a *Professional*, your final mission is to polish the audio to eliminate pops and clicks, earning your *Elite* rank. TTS output can have rough edges, so de-click and apply fade-in/fade-out.

Before the `AudioFormat` setup, de-click to ensure an even byte length:

```java
byte[] audioData = response.getAudioContent().toByteArray();
if ((audioData.length & 1) != 0) {
    byte[] even = new byte[audioData.length - 1];
    System.arraycopy(audioData, 0, even, 0, even.length);
    audioData = even;
}
applyFade(audioData, 20, true); // Fade-in
applyFade(audioData, 20, false); // Fade-out
AudioFormat format = new AudioFormat(24000, 16, 1, true, false);
// Rest of the playback code...
```

Why de-click? For 16-bit PCM mono audio, each sample is 2 bytes. An odd-length byte array means a trailing incomplete sample, which can cause clicks or errors. The code checks if the length is odd (`audioData.length & 1 != 0`) and trims the last byte to ensure even length, aligning with the 2-byte frame size.

Apply fade-in and fade-out:

```java
private void applyFade(byte[] audioData, int fadeMs, boolean isFadeIn) {
    int samplesToFade = (24000 * fadeMs) / 1000; // 20ms = 480 samples
    int startIndex = isFadeIn ? 0 : Math.max(0, audioData.length / 2 - samplesToFade);
    for (int i = startIndex; i < startIndex + samplesToFade && (i * 2 + 1) < audioData.length; i++) {
        int lo = audioData[2 * i] & 0xFF;
        int hi = audioData[2 * i + 1] & 0xFF;
        short sample = (short) ((hi << 8) | lo); // Combine bytes into 16-bit sample
        float gain = isFadeIn ? (float) i / samplesToFade : (float) (startIndex + samplesToFade - i) / samplesToFade;
        int scaled = Math.round(sample * gain); // Apply linear fade
        audioData[2 * i] = (byte) (scaled & 0xFF); // Low byte
        audioData[2 * i + 1] = (byte) ((scaled >>> 8) & 0xFF); // High byte
    }
}
```

What’s happening here?

- **samplesToFade**: Calculates samples for a 20ms fade (24000 * 20 / 1000 = 480 samples).
- **startIndex**: For fade-in, starts at 0; for fade-out, starts at the last 20ms of audio.
- **Sample extraction**: Each 16-bit sample is two bytes. `lo` and `hi` are combined into a `short` using bit-shifting (`hi << 8 | lo`).
- **Gain**: Linearly ramps from 0 to 1 (fade-in) or 1 to 0 (fade-out) over `samplesToFade`.
- **Scaled output**: Applies gain to the sample and splits it back into low and high bytes.

---

If your audio plays with crystal-clear quality and no clicks, you’ve docked at the final station. Congratulations, *Elite Programmer*! You’ve mastered TTS integration, ready to guide commanders across the galaxy with flawless voice synthesis.


### Matrix
👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈

👉[~~Discord~~ - deprecated❗](https://discord.gg/3qAqBENsBm).👈