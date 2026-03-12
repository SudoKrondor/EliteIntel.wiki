# Elite Intel: Your AI Sidekick in Elite Dangerous

Let's jump into the cockpit and talk about Elite Intel—what it does, what it doesn't, and how to make it your trusty wingman.

## What's Elite Intel All About?

Elite Intel is an AI assistant for Elite Dangerous, built to understand your voice and help you navigate the galaxy without memorizing a 50-page command list like some other tools (looking at you, Voice Attack). It listens to what you say and figures out your intent. That's both awesome and tricky. Awesome because you can just talk naturally—no need to recite "engage hyperdrive protocol 47-B." Tricky because you gotta be clear with your words to get the results you want. I'll toss in some examples later to show you what I mean.

The whole stack—Speech-to-Text, AI brain, and Text-to-Speech—can run **completely offline** on your own hardware. No cloud required, no subscription, no data leaving your rig. Or mix and match: local STT with cloud LLM, cloud TTS with local everything else. Your call.

## STT: Turning Your Voice into Action

First up, how does Elite Intel hear you? That's Speech-to-Text (STT). It grabs your voice through your mic, chews it up, and spits it out as text for the AI to process. Pro tip: a decent mic makes a huge difference. The app auto-detects your audio settings, but hit **Recalibrate Audio** on the AI tab before your first session—this tunes the audio engine to your room noise, mic, and audio setup for best results.

**Whisper STT (recommended)**: Elite Intel ships with a built-in Whisper-based speech recognition engine, bundled in the app on both Windows and Linux — no extra downloads or flags needed. Just tick the **Built In Speech Recognition ☑ Use** checkbox on the Settings tab and you're off. No API keys, no cloud, works great.

**Google STT (optional)**: Still supported if you prefer it or already have a key. Works well, but requires an internet connection and a Google Cloud API key.

Either way, STT isn't perfect. *Elite Dangerous* has some seriously tongue-twisting commodity and system names, so if it keeps mishearing you, check the dictionary file in your EliteIntel install directory. Add corrections in the format `"grande"="grandidierite"` and they'll be applied automatically. Found a good one? Share it on Matrix so everyone benefits.

Once your voice is text, the AI decides if you're giving a command, asking a question, or just chatting about the void. Say "lower the landing gear," and it'll flip that switch for you. Clear as a crystal shard. But if you say something vague like "prepare for landing," it's a coin toss—maybe a 70% chance it drops the gear, or it might just say, "Preparing for landing," and do nothing. Why? Because the AI interprets intent, so clarity is key.

## TTS: The AI Talks Back

Text-to-Speech (TTS) is how Elite Intel responds. You've got two options:

**Google TTS (cloud)**: 14 voices to choose from, full personality and profile support. Needs a Google Cloud API key and internet connection.

**Kokoro TTS (built-in offline)**: Fast, local, zero cloud, and built right into the app — no setup, no extra downloads, no separate service to start. Supports the full voice roster and personality system, same as Google TTS. Just check **☑ Use** on the Settings tab and you're done.

Short commands like "deploy hardpoints" or "weapons hot!" usually get a quick action with maybe a brief "Got it." But ask something meaty, like "What's the security status of our next jump?" and it'll give you a full rundown—assuming you've got a system targeted in your nav panel.

## LLM: The Brain Behind the Operation

The Large Language Model (LLM) is Elite Intel's smarts—its ability to reason, decode your ramblings, and keep the convo flowing. You can run it locally via Ollama (free, private, offline) or hook up a cloud provider like xAI, OpenAI, or Anthropic/Claude.

The LLM doesn't just mash keyboard buttons; it can tap into its knowledge base for insights. Ask it to analyze your ship's loadout, and it'll break down the strengths and weaknesses of your build. It's not telling you to rush to an engineer and rebuild your ship—it's just giving its two credits based on what it knows. Your playstyle? That's on you.

You can also ask stuff like, "Analyze local signals" or "What's on the scanners?" The AI digs into in-app session data (like auto-scans or FSS discoveries) and gives you a summary. Here's the catch: not all info is available. If it's on your in-game panels but not in journal files or EDSM, the AI might shrug and say, "No data available." That's because Elite Intel plays nice with the game's Terms of Service and doesn't peek at your in-game memory state. You see it, the AI might not.

## The UI: Less Is More

The user interface? Lean and mean. No endless menus or sliders—just a handful of fields for API keys (only needed for cloud services), a few buttons to start services, and that's it. Everything else happens through voice. Talk to it, mess around, ask weird questions, have fun. It's your Sidekick, not your autopilot. Don't expect it to fly the ship for you. Keep critical controls—speed, direction, FTL, chaff, weapons—in your hands. Because stuff can go wrong: network lag, STT mishearing you, a command not yet coded, or just a random bug. Elite Intel is your buddy, not the commander.

## Join the Community

Got a bug? A feature idea? A wild combo that works great? The community hangs out on **Matrix**—come say hi, file a bug report, or send a pull request. Every contribution makes the app better for everyone flying out there.

Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈

----
Experiment. Play with it. See what it can do. But always stay in control. o7, commander.
