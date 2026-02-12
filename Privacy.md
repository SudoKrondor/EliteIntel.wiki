# EliteIntel Privacy Policy
Hey there, Commander! Welcome to EliteIntel, your sidekick for navigating the wilds of Elite Dangerous. 
We’re all about making your galactic adventures smoother, and we take your privacy as seriously as a 
Thargoid invasion. This policy explains what data we handle, how we use it, and what it means for 
you—all in plain English (or, well, plain Basic). No legal jargon, just the facts, like a good nav beacon.
*Last Updated: October 25, 2025*

# What’s This All About?
EliteIntel is an open-source app (check out our code here on GitHub) that helps you get the most out of 
Elite Dangerous. To do that, we use some fancy tech like speech-to-text (STT), text-to-speech (TTS), and 
large language models (LLM) to process game data and give you helpful insights. But don’t worry—we’re not 
scooping up your data to sell to the highest bidder at Hutton Orbital. Here’s the lowdown on what we do 
with your info.

# What Data Do We Handle?
We don’t collect personal info like your name, address, or favorite station to grab a Lavian Brandy.
## Here’s what EliteIntel does deal with:
- *API Keys:* To talk to our STT, TTS, and LLM services, we use API keys stored encrypted in the SQLite database on your device. These keys are like access codes to the galaxy’s best tech, and we only send them in request headers to the services (Google for STT/TTS, OpenAI or xAI for LLM).

- *Audio Data (STT):* When you use voice commands, your audio gets sent to Google’s Speech-to-Text service to turn it into text. We don’t store or mess with this audio ourselves—it goes straight to Google and follows their Privacy Policy (more on that below).

- *Text Data (TTS):* When we turn text into speech for you, that text gets sent to Google’s Text-to-Speech service. Again, we don’t keep it; Google handles it per their rules.
 
- *Game Data (LLM):* We send relevant Elite Dangerous game data (like mission details or market info) to an LLM provider (either OpenAI or xAI, depending on your setup) to generate helpful responses. This data stays game-focused and is subject to the provider’s privacy policy.

# How Do We Use This Data?
- *API Keys:* These stay in your local database and are only used to authenticate requests to Google, OpenAI, or xAI. Think of them as your ship’s access pass to the galaxy’s tech network.

- *Audio & Text:* Your voice commands and text go to Google for STT and TTS to make the app’s voice features work. Google processes this data to convert audio to text or text to speech, then discards it unless they’ve got specific reasons outlined in their Privacy Policy (like improving services, but only if you opt in).

- *Game Data:* App does not automatically send every game event to an LLM. Instead, the app collects and stores locally only the data  
  relevant to the app functionality. It sends snippets of that data to LLM for processing on user request. The LLM does not 
  have direct access to any game data at all. Not even your commander name is being sent to the LLM. The AI will refer to you
  by your title, honorific, or by the nickname that you provide in the app settings.

# Where Does Your Data Go?
Since EliteIntel is a middleman between you and some awesome third-party services, here’s where your data travels:
- *Google (STT/TTS):* Audio and text for voice features go to Google Cloud’s STT and TTS services. Google’s Privacy Policy governs how they handle it. Good news: Google typically doesn’t keep your audio or text after processing unless you’ve opted into data retention for specific purposes (we don’t enable this by default).

- *OpenAI or xAI (LLM):* Game data sent to the LLM goes to either OpenAI , depending on your configuration. They process it to generate responses, and their privacy policies explain what happens next.

- *Nowhere Else:* We don’t store your data outside of your computer, share it with random third parties, or use it for anything sneaky. Our code’s open-source, so you can peek under the hood at github.com/stone-alex/EliteIntel to confirm!

# Your Rights & Choices
You’re the captain of your ship, so you’ve got control:
- *Check the Code:* Since EliteIntel is open-source, you can review how we handle data on GitHub. No secrets here!

- *Configure Your Setup:* You choose which LLM provider (OpenAI or xAI) to use, and you manage the API keys in your local database. Want to switch providers? Just update your config.

- *Third-Party Policies:* Read up on Google’s, OpenAI’s, or xAI’s privacy policies to understand how they handle data. We rely on them to process your audio, text, and game data, so their rules apply.

- *Delete Your Data:* Since we don’t store your data, there’s nothing for us to delete. If you’re worried about data held by Google, OpenAI, or xAI, check their policies for how to manage it.

# Security: Keeping Your Data Safe
We’re not storing your data, but we still treat those API keys like precious cargo. They’re kept in your local database and only sent securely in request headers. Our app follows Elite Dangerous’s Terms of Service, so no shady stuff here. Plus, being open-source means the community can keep us honest—check our code anytime!

# Changes to This Policy
If we update this policy (say, to add support for a new service or feature), we’ll let you know via the GitHub repo or in-app. Keep an eye on github.com/stone-alex/EliteIntel for the latest.

# Got Questions?
We’re not hiding in a black hole. If you’ve got questions about this policy or how EliteIntel works, open an issue on GitHub or ping us in the Elite Dangerous community. Fly safe, Commander!

### Matrix
👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈

👉[~~Discord~~ - deprecated❗](https://discord.gg/3qAqBENsBm).👈
