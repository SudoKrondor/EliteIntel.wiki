# Implementing an Alternative LLM: (From Clueless to Elite)

Welcome, *Clueless* coder! You’re about to tinker with the Elite Intel core and slot in your own LLM leveling up to *Elite* in the process. This is no small feat—strap in and let’s make that AI sing. The system’s got three main flows to handle: **Command**, **Query**, and **Chat**. Sounds like a breeze? Let’s pop the canopy and dive in.

## Before You Begin: Rules for the Clueless

As a *Clueless* programmer stepping into the void, you need to follow the system’s architecture like it’s a galactic nav chart. Your LLM implementation must run its own threads and implement the following interfaces:

- `AiAnalysisInterface` end point that takes a JsonObject with user input and data to analyze. Returns JsonObject
- `AIChatInterface` Chat with AI about anything
- `AiCommandInterface` Entry point in to the LLM, it analyzes user input and sends it to router for handling
- `AiContextFactory` Creates system prompts for you LLM requests.
- `AiQueryInterface` Responsible for handling queries
- `AIRouterInterface` Routes the commands, queries or chats to appropriate handlers / end points

No constructor dependency injections—none, zilch, zero, nada.

Implement the local thread start() and stop() for the `AiCommandInterface` The LLM impl will be making web calls. This needs to run separatly from UI, STT and TTS threads.

The `ApiFactory` class will pick up your implementation via your API key format, so keep it simple: `MyLLMImpl.getInstance();`. That’s the entry point, no fancy parameters allowed.

Don’t hard-code command or query handling either. Use `CommandHandlerFactory` and `QueryHandlerFactory` to fetch registered handlers dynamically. Here’s how it looks:

```java
private static final MyResponseRouter INSTANCE = new MyResponseRouter();

public static MyResponseRouter getInstance() {
    return INSTANCE;
}

private MyResponseRouter() {
    this.commandHandlers = CommandHandlerFactory.getInstance().registerCommandHandlers();
    this.queryHandlers = QueryHandlerFactory.getInstance().registerQueryHandlers();
    // Initialize your LLM here, no dependencies!
}
```

And no, you can’t just swap the URL in `GrokClient` and point to your LLM. That’s a one-way ticket to a black hole of errors. Follow the rules, and you’ll level up from *Clueless* to *Mostly Clueless* in no time.

## The Big Picture

Now that you’re *Mostly Clueless*, here’s the deal: the player speaks into their mic—maybe clear as a laser, maybe mumbling like they’re chewing void opal. The Speech-to-Text (STT) turns that audio into text and hands it to *your* LLM. Your job? Make that text trigger something awesome, like deploying the cargo scoop or answering a question about illicit cargo. Let’s break it down.

## Step 1: Catch the Player’s Voice

As a *Mostly Clueless* coder, your LLM needs to grab the player’s voice input by subscribing to the `UserInputEvent`. Here’s the code to get you started:

```java
@Subscribe
@Override
public void onUserInput(UserInputEvent event) {
    processVoiceCommand(event.getUserInput(), event.getConfidence());
}
```

The `event.getUserInput()` gives you the STT text, and `event.getConfidence()` is a float (1.0 = crystal clear, 0.03 = garbled mess). If the confidence is below 0.5, don’t bother—send a quick “Say again?” to the Text-to-Speech (TTS):

```java
EventBusManager.publish(new VoiceProcessEvent("Say again?"));
```

If the confidence is solid (0.5 or higher, tweak based on your LLM’s chops), pass the text to your LLM for processing. Most decent LLMs thrive at 90% confidence, but if yours can handle lower, go wild. Check `AiRequestHints.supportedCommands` and `AiRequestHints.supportedQueries` to know what actions or questions you’re dealing with. Congrats—you’re now *Competent*!

## Step 2: Commands—Make Stuff Happen

As a *Competent* programmer, you’re ready to handle commands. If the player says, “Open cargo hatch,” your LLM classifies it as a **command** and outputs a `JsonObject` like:

```json
{
  "type": "command",
  "action": "cargo_scoop",
  "response_text": "Opening cargo hatch, boss!",
  "params": {}
}
```

Your `YourResponseRouter` sees `type: command` and routes it to `handleCommand`, which picks a handler from a map based on the `action` (`cargo_scoop`). The router calls `handle(params, responseText)` on the handler, and boom—the cargo scoop opens, and the TTS announces, “Opening cargo hatch, boss!” Done.

To pull this off, craft a killer prompt for your LLM. The `generatePlayerInstructions` method in the interface contract shows you how to list supported commands and queries. Commands look like:

```java
CARGO_SCOOP("cargo_scoop", "ToggleCargoScoop", GenericGameController.class)
```

- `cargo_scoop`: What your LLM maps to.
- `ToggleCargoScoop`: The game’s internal binding (your LLM does not see this).
- `GenericGameController.class`: The handler that triggers the action.

Got that much working? Congratulations! You are promoted to **Experienced** programmer.

## Step 3: Custom Commands—Get Fancy

Now that you’re *Experienced*, you can flex custom commands. For example:

```java
SET_MINING_TARGET("set_mining_target", "<material>", "mining_target", SetMiningTargetHandler.class)
```

If the player says, “We’re mining tritium,” your LLM should classify it as `set_mining_target` and return:

```json
{
  "type": "command",
  "action": "set_mining_target",
  "response_text": "Setting mining target to tritium, my lord!",
  "params": {"material": "tritium"}
}
```

The `SetMiningTargetHandler` grabs the `material` from `params`:

```java
@Override
public void handle(JsonObject params, String responseText) {
    JsonElement material = params.get("material");
    // Process the material
}
```

If `material` is missing, the handler logs, “mining target is not set.” Seeing that? Your LLM’s prompt needs work. Fix it, and you’re on your way to *Professional*!

## Step 4: Queries—Get Chatty

To get to *Professional* level, queries are your next challenge. If the player asks, “Check our cargo, any illegal booze on board?” your LLM classifies it as a **query** and returns:

```json
{
  "type": "query",
  "action": "query_analyze_on_board_cargo",
  "response_text": "Moment...",
  "details": "most likely empty in this case"
}
```

The `YourResponseRouter` sends this to `handleQuery`. Two outcomes:

1. **No specific handler**: Falls back to the general convo handler (`GENERAL_CONVERSATION.getAction()`) with follow up = true.
2. **Matching handler**: The `AnalyzeCargoHoldHandler` pulls data from the session:

```java
Object cargo = playerSession.get(PlayerSession.SHIP_CARGO);
Object loadout = playerSession.get(PlayerSession.SHIP_LOADOUT_JSON);
```

It bundles this with the user’s input and calls `analyzeData` on the `BaseQueryAnalyzer`, hitting your impl of `AiAnalysisInterface`. Your LLM processes the data and input, returning:

```json
{
  "response_text": "We got ten units of Konga Ale, Sarg!",
  "details": "Some optional deets"
}
```

If the query needs follow-up, see the example with `requiresFollowUp` flag in my `GrokResponseRouter` on how to loop back with more context.

## Step 5: Chat—Keep It Flowing

For free-form **chat** responses (no specific `action`), the router sends the `response_text` and `details` to the TTS for vocalization. This is for when the player’s just vibing with the AI. Those chats may have queries, "What's your favorite Motörhead album?". AI uses its general knowledge and replies "Ace of Spades, of course, Viscount!" Running Smooth, congrats, you have been promoted to **Professional** Programmer!

## Pro Tips

- **Prompt Engineering**: Your LLM’s only as good as its prompts. Study `generatePlayerInstructions` to structure commands, queries, and context.
- **Debugging**: Check the `logs` directory. Errors like “mining target is not set” mean your LLM’s JSON is off—fix that prompt!
- **Test Like a Madman**: Throw low-confidence inputs, weird phrases, and edge cases at your LLM. It must handle “Open the cargo hatch, uh, like, now!” and support all current and future commands/queries.
- **Keep It Light**: This is Elite Intel, not a data slog. Keep your code tight and responses snappy, like a Viper dodging plasma accelerators.

## Elite Programmer: The Final Frontier

So, you’ve made it this far…

Your commands are firing flawlessly, your chats are vibing, and your queries are answering like a pro.
Congratulations, commander—your developer rank is *Professional*! Now, the big one: how do you reach
*Elite*?

My LLM implementation via xAI supports cadence and personalities without repeatedly calling the user
“commander” or starting responses with “Well, commander” like a ship’s parrot. Instead, it uses either
player name, or military rank, or honorific derived from the highest military rank, or says 'mate',
'bro', 'dude', 'sys', etc. depending on its mood, selected personality, and profile. Those can
be swapped by the user on the fly.

How? It’s all in the art of fine-tuning LLM prompts. The magic lies in the
`AiContextFactory::generatePlayerInstructions` specifically in the
`appendBehavior(sb)` part of the method—study it closely. The devil’s in the details.
Add cadence and behavior tailored to your LLM,
diving into its documentation or experimenting until it clicks. For the IMPERIAL profile,
it must sound British; for FEDERATION, American; for ALLIANCE, a mix of both.
Check the `AIPersonality` enum for definitions:

```java
AIPersonality personality = SystemSession.getInstance().getAIPersonality();
```

Remap it if needed for your LLM.

Include these instructions in your prompts:

- Spell out numerals in full words (e.g., two hundred eighty-five for 285, twenty-seven for 27).
- Use gravity units in G, temperature units in Kelvin (provide Celsius conversion), and mass units in metric.
- Round billions to the nearest million, millions to the nearest two hundred fifty thousand.
- Start responses directly with the requested information, avoiding fillers like “noted,” “well,” “right,” or “understood.”

If your LLM can’t handle cadence or personalities (rogue, unhinged, etc.), be upfront. Trigger a voice prompt to inform users: “This LLM does not support personality profiles or cadence.” Most decent LLMs should manage this, though.

Mastered that? Congrats, commander—you’re promoted to *Elite Programmer*!

## Wrap-Up

That’s the deal, *Elite* coder. You’ve got the blueprint to slot your LLM into Elite Intel’s core. Commands trigger actions, queries deliver answers, and chats keep the vibe alive. Test it, tweak it, and ping me on Discord if you hit a snag. Let’s make this AI the slickest Sidekick in the galaxy. o7!

### Matrix
👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈

👉[~~Discord~~ - deprecated❗](https://discord.gg/3qAqBENsBm).👈