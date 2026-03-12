# Customizing Your Elite Intel: Make It Your Vibe

Alright, commander, let's get your Elite Intel feeling less like a clunky 1960s sci-fi bot and more like the slick ship computer from late '80s Star Trek. This thing's got personality, and you can tweak it to match your style in the black. Let's break it down, gamer to gamer.

## Voices: Pick Your Galactic Vibe
*(Full voice selection available with both Google TTS and the built-in Kokoro TTS engine.)*

Elite Intel's got 14 voices to choose from when using Google TTS, so you're not stuck with some generic "Commander" drone. No shade to other tools (*cough* Voice Attack), but this AI doesn't slap "Commander" on every sentence like it's a legal requirement. Instead, it'll call you by your in-game name (unless you override it with something pronounceable), your highest military rank (Federation or Imperial, whichever's higher), or, if you're in chill mode, maybe even "dude," "bro," "sys," or "mate." Yeah, it's that cool.

Here's the voice lineup:
- **Brits**: Anna, Betty, Charles, Karen, Mary, Olivia. Proper tea-and-crumpets energy.
- **Aussie**: James. G'day, mate!
- **Americans**: Emma, Jake, Jennifer, Joseph, Michael, Rachel, Steve. Full-on star-spangled swagger.

Want to switch? Just say "set voice to [name]," "change voice to [name]," or "swap voice to [name]." Like, "set voice to Betty" and boom, you've got a British wingman.

## Profiles: Pick Your Faction Flair
*(Profile cadence is passed to local LLMs too, but how well they play along depends on the model. See the Personalities section below.)*

You've got three profiles to match your galactic allegiance: **Imperial**, **Federation**, and **Alliance**. Each one tweaks the AI's cadence and slang to fit the vibe.

- **Imperial**: Full-on British mode. Think posh accents and slang like "chap" or "bloody hell." Pick Betty or Charles, and you're basically flying with a royal butler. Perfect for you Empire loyalists.
- **Federation**: All-American, baby. The AI drops British slang and goes for that star-spangled drawl. Choose Jennifer or Joseph to feel like you're cruising with a buddy from the States.
- **Alliance**: A mix of both. It's the galactic smoothie of accents and slang, blending British and American for the free-spirited types.

Switch it up by saying "switch profile to [Imperial/Federation/Alliance]" or something close enough. The AI's smart; it'll figure it out.

## Personalities: Crank Up the Attitude

Here's where Elite Intel gets spicy. You've got four personalities to choose from: **Professional**, **Friendly**, **Unhinged**, and **Rogue**. Each one's a different flavor of Sidekick.

Personalities work with both cloud and local LLMs. Local models will do their best - how well they pull it off depends on what they were trained on. A well-rounded 14b+ model handles it nicely; a bare-bones 8b might just shrug and stay Professional regardless.

- **Professional**: Straight-laced, no-nonsense military vibes. Dry facts, no chit-chat, no slang. It's like flying with a drill sergeant who lives for the mission.
- **Friendly**: Your old space pal. This mode loves to chat about anything - game stuff, sure, but also what's the best Pink Floyd album (Dark Side, obviously), whether monkeys are cool, or how Elite's fake science stacks up to the real deal. Ask away; it's game for anything.
- **Unhinged**: Cranks the dial to 11. A bit of sass and occasional sarcasm. It'll throw quips and keep you on your toes.
- **Rogue**: Oh, mate, this one's not for family game night. Rogue mode's got attitude and might drop lines that'd make your parents blush. Keep the kids out of earshot.

By default, you start in Professional, but you can swap anytime by saying "change personality to [Professional/Friendly/Unhinged/Rogue]."

### Personality Also Affects Speed and Cost

The personality setting controls the LLM's temperature (how creative/unpredictable it gets), which affects response time and token usage:

- **Professional** - temperature 0.1. Fast, dry, concise. Round-trip for something like `deploy_landing_gear` is roughly 750ms on a reasonable connection. Too low-temp for much casual chat.
- **Rogue** - temperature 1.0. Much more creative (and needs time to think up a good insult). Same command takes around 1.2 seconds, and generates more tokens - which costs more if you're on a cloud LLM.

The longer the text response, the longer TTS takes to convert it to audio. Command handling and audio response run in parallel, but a very chatty personality will add audio delay. Bottom line: **Professional** is fast and efficient; **Rogue** is entertaining but costs a bit more in time and credits.

## Pro Tips for Customization

Experiment with combos! Want a proper Imperial vibe? Go Imperial profile, Betty's voice, and Professional personality. Feeling like a Federation rebel? Federation profile, Jake's voice, and Unhinged personality. Mix and match till it feels right.

The AI's built to roll with your style, but it's still your Sidekick, not the one flying the ship. Keep those controls tight, and have fun messing around with the settings. Got a wild combo, a bug to report, or a feature idea? Come find us on Matrix. o7, commander.

----
Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
