# Implementing an Alternative STT: From Clueless to Elite

Welcome, *Clueless* coder! You’re about to craft the ears for the Elite Intel companion app, turning raw audio into crisp commands for *Elite Dangerous*. This guide will rocket you from *Clueless* to *Elite Programmer*. Buckle up, keep it fun, and let’s make that speech-to-text (STT) module hum like a tuned FSD.

---

## Before You Begin: Rules for the Clueless

You’re stepping into the void, commander, so let’s set the nav chart straight. The Elite Intel app crafted to be modular, and your STT module must play nice. Here’s the deal:

- **No platform-specific shenanigans.** No JNI, no Java-to-Python wrappers, no native DLLs. Keep it clean, like a freshly painted Anaconda.
- **DRY is the law.** *Do Not Repeat Yourself*—unless you want your code to sound like a broken GalNet broadcast looping “buy low, sell high.”
- **Single Responsibility Principle (SRP).** One module, one job. Your STT module listens, transcribes, and hands off text—no moonlighting as a cargo scanner.
- **Libraries in `app/build.gradle`.** Add your dependencies in the *app/* module’s `build.gradle`, not the project root. Use only public repos—no sketchy private archives or localhost stashes.
- **Singleton pattern, no constructor injections.** Your module must stand alone, self-sufficient, like a lone Sidewinder in the black. No dependency baggage.
- **Dynamic loading via API key.** Your module gets picked up by `ApiFactory` and `KeyDetector` based on your API key format. Implement `MySTTImpl.getInstance()`—no parameters, no fuss.
- **Event-driven architecture.** To talk to the LLM, publish a `UserInputEvent` via `EventBusManager`. More on that soon.

Follow these rules, and you’ll jump from *Clueless* to *Mostly Clueless* faster than a Krait boosting through a mail slot. o7!

---

## Step 1: Implementing the STT Interface

Now that you’re *Mostly Clueless*, let’s wire up the ears. Your STT module lives in the `elite.intel.ai.ears` package and must implement the `EarsInterface`:

```java
public interface EarsInterface {
    void start();
    void stop();
}
```

Just two methods—`start()` and `stop()`—to fire up and shut down your STT service on its own thread. Your job? Analyze the user’s audio hardware, set an RMS (Root Mean Square) threshold, and keep the audio stream clearer than a Vulture’s cockpit canopy. Mess this up, and your STT will choke on noise like a Thargoid beacon in a neutron storm.

Lucky for you, I’ve got your six. Use the `AudioFormatDetector` to sniff out the user’s audio setup (44.1kHz, 48kHz, or—stars forbid—16kHz boomer-tech). Then, lean on `AudioCalibrator` to set the RMS threshold. Here’s how:

```java
AudioSettingsTuple<Integer, Integer> formatResult = AudioFormatDetector.detectSupportedFormat();
this.sampleRateHertz = formatResult.getSampleRate();
this.bufferSize = formatResult.getBufferSize();
```

Run this in your `start()` method. Then calibrate the RMS thresholds:

```java
SystemSession systemSession = SystemSession.getInstance();
Double rms_threshold_high = (Double) systemSession.get(SystemSession.RMS_THRESHOLD_HIGH);
Double rms_threshold_low = (Double) systemSession.get(SystemSession.RMS_THRESHOLD_LOW);

if (rms_threshold_high == null || rms_threshold_low == null) {
    EventBusManager.publish(new AppLogEvent("Calibrating audio..."));
    AudioSettingsTuple<Double, Double> rmsThresholds = AudioCalibrator.calibrateRMS(sampleRateHertz, bufferSize);
    this.RMS_THRESHOLD_HIGH = rmsThresholds.getSampleRate();
    this.RMS_THRESHOLD_LOW = rmsThresholds.getBufferSize();
} else {
    this.RMS_THRESHOLD_HIGH = rms_threshold_high;
    this.RMS_THRESHOLD_LOW = rms_threshold_low;
    log.info("RMS thresholds calibrated: High: {}, Low: {}", this.RMS_THRESHOLD_HIGH, this.RMS_THRESHOLD_LOW);
}
```

Nailed it? Congrats, commander—you’re now a *Novice Programmer*! Your STT module’s ready to listen sharper than a Fer-de-Lance locking on target.

---

## Step 2: Running Your STT in Its Own Thread

As a *Novice Programmer*, it’s time to spin up that thread and get your STT humming. You’ll need an `AtomicBoolean` to track listening state and a `Thread` to keep things running smoothly:

```java
private final AtomicBoolean isListening = new AtomicBoolean(true);
private Thread processingThread;
```

In your `start()` method, check if the thread’s already running to avoid a double-boost disaster:

```java
if (processingThread != null && processingThread.isAlive()) {
    log.warn("Speech recognition already active—hold your thrusters!");
    return;
}
isListening.set(true);
```

Next, initialize your STT client using your API key from `ConfigManager`:

```java
String apiKey = ConfigManager.getInstance().getSystemKey(ConfigManager.STT_API_KEY);
try {
    this.speechClient = createSpeechClient(); // Your STT client setup
    log.info("SpeechClient initialized with API key—ready to roll!");
} catch (Exception e) {
    log.error("SpeechClient init failed: {}", e.getMessage());
    throw new RuntimeException("SpeechClient borked!", e);
}
```

Now, fire up the thread to handle streaming:

```java
this.processingThread = new Thread(this::startStreaming);
this.processingThread.start();
log.info("SpeechRecognizer blasting off in its own thread!");
```

Don’t forget the `stop()` method to shut things down cleanly:

```java
@Override
public void stop() {
    isListening.set(false);
    if (speechClient != null) {
        speechClient.close();
        log.info("SpeechClient powered down.");
    }
    if (processingThread != null) {
        processingThread.interrupt();
        log.info("Processing thread grounded.");
    }
}
```

The `startStreaming()` method is where the magic happens—streaming audio to your STT provider. Check my `GoogleSTTImpl` for inspiration, but it’ll depend on your provider’s API. Got this running? Awesome—you’re now a *Competent Programmer*! Your module’s purring like a well-tuned Asp Explorer.

---

## Step 3: Streaming Audio with RMS Gate

Welcome to *Competent* rank, commander! Let’s dive into `startStreaming()` and add an RMS gate to filter out noise—like ignoring a pirate’s demands in a haz-res. Your loop will grab audio, check RMS levels, and only send meaningful data to the STT service.

Here’s the core loop:

```java
while (isListening.get()) {
    AudioFormat format = new AudioFormat(sampleRateHertz, 16, CHANNELS, true, false);
    DataLine.Info info = new DataLine.Info(TargetDataLine.class, format);
    try (TargetDataLine line = (TargetDataLine) AudioSystem.getLine(info)) {
        log.info("Streaming format: SampleRate={}, Channels={}", sampleRateHertz, CHANNELS);
        line.open(format, bufferSize);
        line.start();
        byte[] buffer = new byte[bufferSize];

        while (isListening.get() && line.isOpen()) {
            int bytesRead = line.read(buffer, 0, buffer.length);
            if (bytesRead > 0) {
                byte[] trimmedBuffer = new byte[bytesRead];
                System.arraycopy(buffer, 0, trimmedBuffer, 0, bytesRead);
                // Send to STT service—details depend on your provider
            }
        }
    } catch (LineUnavailableException | IllegalArgumentException e) {
        log.error("Audio capture failed: {}", e.getMessage());
    } finally {
        try {
            Thread.sleep(RESTART_DELAY_MS);
        } catch (InterruptedException e) {
            log.warn("Restart interrupted—aborting!", e);
            Thread.currentThread().interrupt();
        }
    }
}
```

Now, add the RMS gate to avoid sending background noise (like your cat knocking over your mug):

```java
boolean isActive = false;
int consecutiveVoice = 0;
int consecutiveSilence = 0;
long lastAudioSentTime = System.currentTimeMillis();

while (isListening.get() && line.isOpen() && (System.currentTimeMillis() - streamStartTime) < STREAM_DURATION_MS) {
    int bytesRead = line.read(buffer, 0, buffer.length);
    if (bytesRead > 0) {
        byte[] trimmedBuffer = new byte[bytesRead];
        System.arraycopy(buffer, 0, trimmedBuffer, 0, bytesRead);
        double rms = calculateRMS(trimmedBuffer, bytesRead);

        if (rms > RMS_THRESHOLD_HIGH) {
            consecutiveVoice++;
            consecutiveSilence = 0;
        } else {
            consecutiveVoice = 0;
            if (rms < RMS_THRESHOLD_LOW) {
                consecutiveSilence++;
            } else {
                consecutiveSilence = 0;
            }
        }

        if (!isActive && consecutiveVoice >= ENTER_VOICE_FRAMES) {
            isActive = true;
            log.debug("VAD: Voice detected—locking on!");
        }
        if (isActive && consecutiveSilence >= EXIT_SILENCE_FRAMES) {
            isActive = false;
            log.debug("VAD: Silence detected—standing by.");
        }

        long currentTime = System.currentTimeMillis();
        boolean sendKeepAlive = (currentTime - lastAudioSentTime) >= KEEP_ALIVE_INTERVAL_MS;

        if (isActive || sendKeepAlive) {
            lastAudioSentTime = currentTime;
            // Send audio to STT service
            log.debug(isActive ? "Sending voice audio, RMS: {}" : "Sending keep-alive (silence)", rms);
        } else {
            log.debug("Skipping send (silence, RMS: {})", rms);
        }
    }
}
```

Check your STT provider’s docs for stream limits (e.g., Google STT caps at five minutes, so restart at four minutes fifty). Keep-alive pings save credits by avoiding pointless data sends. Got this wired? Congrats—you’re a *Master Programmer*! Your STT’s slicing through noise like a plasma accelerator.

---

## Step 4: Processing Transcriptions and Streaming Mode

As a *Master Programmer*, it’s time to handle transcriptions and respect the player’s streaming mode. When your STT provider sends back a transcription (e.g., `StreamingRecognitionResult` for Google), process it like this:

```java
private void processStreamingRecognitionResult(StreamingRecognitionResult result) {
    String transcript = result.getTranscript().trim();
    float confidence = result.getConfidence();
    String sanitizedTranscript = DaftSecretarySanitizer.getInstance().correctMistakes(transcript);
```

The `DaftSecretarySanitizer` fixes common STT flubs using `dictionary/stt-correction-dictionary.txt` (e.g., “treat you” becomes “tritium”). Then, check if streaming mode is on:

```java
boolean isStreamingModeOn = SystemSession.getInstance().isStreamingModeOn();
if (isStreamingModeOn) {
    String voiceName = SystemSession.getInstance().getAIVoice().getName();
    if (sanitizedTranscript.toLowerCase().startsWith("computer") || sanitizedTranscript.toLowerCase().startsWith(voiceName.toLowerCase())) {
        sendToAi(sanitizedTranscript.replace("computer,", "").replace(voiceName.toLowerCase() + ",", ""), confidence);
    }
} else {
    sendToAi(sanitizedTranscript, confidence);
}
```

Send the sanitized transcript to the LLM:

```java
private void sendToAi(String sanitizedTranscript, float confidence) {
    EventBusManager.publish(new TTSInterruptEvent());
    AudioPlayer.getInstance().playBeep(); // Notify user: we’re on it!
    log.info("Processing transcript: {}", sanitizedTranscript);
    EventBusManager.publish(new UserInputEvent(sanitizedTranscript, confidence));
}
```

Nailed the transcription flow? You’re now a *Professional Programmer*! Your STT’s feeding clean text to the LLM like a well-oiled cargo scoop.

---

## Step 5: Error Handling and Exponential Backoff

To hit *Elite* rank, you need resilience. Network hiccups or server glitches shouldn’t crash your module. Wrap your streaming logic in a try-catch and implement exponential backoff for retries:

```java
int retryCount = 0;
int maxRetries = 5;
try {
    // Your streaming logic here
} catch (Exception e) {
    log.error("Streaming failed: {}", e.getMessage());
    if (retryCount < maxRetries) {
        retryCount++;
        long backoffMs = (long) Math.pow(2, retryCount) * 1000; // 2s, 4s, 8s, etc.
        log.info("Retrying after {}ms (attempt {}/{})", backoffMs, retryCount, maxRetries);
        try {
            Thread.sleep(backoffMs);
        } catch (InterruptedException ie) {
            log.error("Backoff interrupted", ie);
            Thread.currentThread().interrupt();
            return;
        }
        if (speechClient != null) {
            speechClient.close();
        }
        try {
            speechClient = createSpeechClient();
        } catch (Exception ce) {
            log.error("Failed to recreate SpeechClient: {}", ce.getMessage());
            return;
        }
    } else {
        log.error("Max retries reached—aborting!");
        EventBusManager.publish(new AppLogEvent("STT max retries hit; pausing listener."));
        stop();
    }
}
```

This retries with increasing delays (2s, 4s, 8s, etc.) up to `maxRetries`, then gracefully shuts down. Your module’s now tougher than a Cutter in a conflict zone.

Mastered this? Congratulations, commander—you’re an *Elite Programmer*! Your STT module’s as sharp as a Corvette’s beam lasers, feeding flawless transcripts to the LLM.


## Pro Tips

- **Prompt Engineering:** The LLM’s only as good as the text you feed it. Ensure `DaftSecretarySanitizer` catches every “treat you” to “tritium” flub.
- **Debugging:** Watch the `logs` directory. Errors like “low confidence transcript” mean your RMS gate or STT provider needs tuning.
- **Test Like a Pirate:** Throw weird inputs at your module—mumbled commands, background noise, or “Computer, deploy hardpoints, like, yesterday!” It must handle them all.
- **Keep It Snappy:** Elite Intel’s no sluggish Hauler. Optimize your thread and RMS gate to keep latency lower than a Clipper’s heat signature.

---

## Wrap-Up

That’s the blueprint, *Elite Programmer*! Your STT module’s now the slickest Sidekick in the galaxy, turning player mumbles into crystal-clear commands. Test it, tweak it, and ping me on Discord if you hit an asteroid. Let’s keep this app boosting through the stars. o7!
### Matrix
👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈

👉[~~Discord~~ - deprecated❗](https://discord.gg/3qAqBENsBm).👈