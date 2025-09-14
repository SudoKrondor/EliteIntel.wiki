# Implementing an Alternative LLM: Hack the Brain, Commander!

Yo, you’ve decided to tinker with the Elite Intel core and slot in your own LLM. Respect—that’s some next-level engineering. The AI’s got three main flows to handle: **Command**, **Query**, and **Chat**. Sounds simple, right? Well, let’s crack open the hood and see what’s what.

## Before You begin
Your code must follow some rules defined by the architecture. Your LLM impl must maintain it’s own threads. Implement the contract from `AiAnalysisInterface`, `AIChatInterface`, `AiCommandInterface`, `AiContextFactory`, `AiQueryInterface` and `AIRouterInterface` interfaces. It must not have any constructor dependency injections as it will be automatically picked up by `ApiFactory` class via your API key format. So your instantiation must be ‘MyLLMImpl.getInstance();’ that’s it. No dependency injection. Do not hard-code handling of commands or queries use `CommandHandlerFactory` and `QueryHandlerFactory` to get registered handlers.


```java
    private static final MyResponseRouter INSTANCE = new MyResponseRouter();

    public static MyResponseRouter getInstance() { // <-- no parameters to passed to invocation
        return INSTANCE;
    }


    private MyResponseRouter() // <-- no parameters to passed to construcor
       this.commandHandlers = CommandHandlerFactory.getInstance().registerCommandHandlers();
       this.queryHandlers = QueryHandlerFactory.getInstance().registerQueryHandlers();
...
```

And no, you can not just swap the URL in GrokClient and point my Grok impl to your LLM. That will end in tears. These are the rules.




## The Big Picture

Here’s the vibe: the player mumbles something into their mic—maybe it’s crystal clear, maybe it’s like they’re gargling void opal. The Speech-to-Text (STT) grabs that audio, turns it into text, and hands it to *your* LLM implementation. Your job? Make that text do something cool, whether it’s popping the cargo hatch or answering a question about illegal booze in the hold. Let’s break it down.


## Step 1: Catch the Player’s Voice

Your LLM hooks into the system by subscribing to the `UserInputEvent`. Here’s how you grab that sweet, sweet voice input:

```java
@Subscribe
@Override
public void onUserInput(UserInputEvent event) {
    processVoiceCommand(event.getUserInput(), event.getConfidence());
}
```

The `event.getUserInput()` is the text from the STT, and `event.getConfidence()` is a float (1.0 = 100% confidence, 0.03 = 3% garbled nonsense). If the confidence is trash (say, below 0.5), don’t waste your cycles. Fire off a quick “Say again?” to the Text-to-Speech (TTS) like this:

```java
EventBusManager.publish(new VoiceProcessEvent("Say again?"));
```

If the confidence is decent—50% or higher (tweak this based on your LLM’s swagger)—send that text to your LLM for processing. Pro tip: most good LLMs vibe around 90% confidence, but if yours can handle lower, go for it. Check `AiRequestHints.supportedCommands` and `AiRequestHints.supportedQueries` to see what actions or questions you’re working with.

## Step 2: Commands—Make Stuff Happen

Let’s say the player says, “Open cargo hatch.” Your LLM needs to classify this as a **command** and spit out a `JsonObject` like:

```json
{
  "type": "command",
  "action": "cargo_scoop",
  "response_text": "Opening cargo hatch, boss!",
  "params": {}
}
```

The `YourResponseRouter` should see the `type: command` and route it to the `handleCommand` method, which picks a handler from a map based on the `action` (`cargo_scoop` in this case). That handler runs `handle(params, responseText)`, and boom—the cargo scoop pops open, and the TTS says, “Opening cargo hatch, boss!” Done.

To make this magic happen, you’ll need to craft a solid prompt for your LLM. Check out the `generatePlayerInstructions` method in the interface contract for inspo. It passes the list of supported commands and queries so your LLM can map the player’s input to the right action. Commands are defined like:

```java
CARGO_SCOOP("cargo_scoop", "ToggleCargoScoop", GenericGameController.class)
```

- `cargo_scoop`: What the LLM sees and maps to.
- `ToggleCargoScoop`: The internal game binding (your LLM doesn’t care about this).
- `GenericGameController.class`: The handler that punches the right key on the keyboard.

## Step 3: Custom Commands—Get Fancy

Want to go beyond basic key presses? Custom commands let you flex. Take this example:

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

The `SetMiningTargetHandler` grabs the `material` from `params` like:

```java
@Override
public void handle(JsonObject params, String responseText) {
    JsonElement material = params.get("material");
    // Do stuff with material
}
```

If your LLM flubs it and `material` comes back empty, the handler will log, “mining target is not set.” If you see that, your LLM’s dropping the ball—fix that prompt!

## Step 4: Queries—Get Chatty

Queries are where things level up. The player asks, “Check our cargo, any illegal booze on board?” Your LLM classifies it as a **query** and returns something like:

```json
{
  "type": "query",
  "action": "query_analyze_on_board_cargo",
  "response_text": "Moment...",
  "details": "most likely empty in this case"
}
```

The `YourResponseRouter` sends this to `handleQuery`. Two possibilities:

1. **No specific handler**: It falls back to the general convo handler (`GENERAL_CONVERSATION.getAction()`).
2. **Matching handler**: The `AnalyzeCargoHoldHandler` grabs data from the session, like:

```java
Object cargo = playerSession.get(PlayerSession.SHIP_CARGO);
Object loadout = playerSession.get(PlayerSession.SHIP_LOADOUT_JSON);
```

It bundles this with the user’s input and calls `analyzeData` on the `BaseQueryAnalyzer`, which hits your `AiAnalysisInterface` implementation. Your LLM gets the data and input, then returns:

```json
{
  "response_text": "We got 10 units of Konga Ale, Sarg!",
  "details": "Some optional deets"
}
```

If the query needs follow-up (like a back-and-forth chat), check the `requiresFollowUp` flag in `GrokResponseRouter` for how to loop back to your LLM with more context.

## Step 5: Chat—Keep It Flowing

If the response is classified as **chat** (no specific `action`), the router just sends the `response_text` and any `details` to the TTS for vocalization. This is for freeform convos where the player’s just vibing with the AI.

## Pro Tips

- **Prompt Engineering**: Your LLM’s only as good as the prompts you feed it. Study the `generatePlayerInstructions` method to see how to structure commands, queries, and context.
- **Debugging**: Check the logs in the `logs` directory. If you’re seeing “mining target is not set” or other errors, your LLM’s output is off—tighten up that JSON.
- **Test Like a Madman**: Run your LLM with low-confidence inputs, weird player phrases, and edge cases. Make sure it doesn’t choke on “Open the cargo hatch, uh, I mean, like, now!”. **Your LLM must support all existing and future commands and queries.**
- **Keep It Light**: This is Elite Intel, not a bureaucracy sim. Keep your code clean and your responses snappy, like a Vulture dodging missiles.

## Wrap-Up

That’s the deal, commander. You’ve got the blueprint to slot your LLM into Elite Intel’s brain. Commands punch keys, queries dig for answers, and chats keep the vibe alive. Test it, tweak it, and ping me on Discord if you hit a snag. Let’s make this AI the slickest co-pilot in the galaxy. o7!