# LE CS Agent

![LE CS Agent chat: an answered programming question with highlighted Python tests, the list of saved conversations, model, persona and thinking mode on the left, provider usage below (lab copy, invented data)](assets/le-cs-agent-chat-conversation.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs on my own server.

LE CS Agent is a coding workstation in the browser. It puts chat with AI models from eight providers next to a real terminal: the model answers, researches, proposes a command and works on with what came out of it. It lists the free models of every provider with their published scores, moves on to the next model when one fails, reads attached files and screenshots, and keeps every conversation. I built it so that many models can be used from one window instead of eight websites.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | JavaScript, Node.js, Fastify, WebSockets |
| Data | DuckDB |
| Interface | HTML, CSS, xterm.js terminal |
| Research | SearXNG, Brave Search or Tavily |

## Model library

The model library brings together OpenRouter, the Hugging Face router, Groq, Cerebras, Mistral, NVIDIA, Google and Pollinations. Each card shows the provider, whether the model is free, what it can read, the size of its context, the longest answer, and the intelligence, coding and agentic scores the provider publishes. The list can be searched, sorted and narrowed by category, price and provider, and a model that suits can be marked as a favourite or taken straight into the chat. With the model set to automatic, a failing model is skipped and the next suitable one is tried.

![LE CS Agent model library: 86 models with provider, price, context size and published scores, with search, category, price and provider filters (lab copy, invented data)](assets/le-cs-agent-model-library.png)

## Working modes

Six working modes tell the model what kind of result is expected, from a plain answer to a code review with evidence. Research mode searches the web, reads the pages it found and cites them, so a claim can be checked. Text files and screenshots can be attached to a question, a **Thinking Mode** switch uses the native reasoning of the models that have it, and personas set the role and temperature for recurring work. Notes and skills hold what should be remembered between conversations.

## Terminal

A full terminal sits above its own chat. The model can suggest a shell command, and it then continues from the real result. The changed files can be reviewed and then accepted or rolled back.

![LE CS Agent terminal: disk usage listing in the terminal above, and below it the conversation in which the model proposed the command and explained the result (lab copy, invented data)](assets/le-cs-agent-terminal-agent-command.png)

## Run history

Every agent task is recorded as a run with its mode, model and outcome. A run has limits for turns, commands, tokens, time and money. Free-only mode blocks paid models altogether. The history keeps the commands and their output.

![LE CS Agent run history: twelve tasks with their mode, model and result, from completed to cancelled, interrupted and timed out (lab copy, invented data)](assets/le-cs-agent-run-history.png)

## Model tests

A listed model is not always a working one. The test screen sends the same one-word task to the models, then shows which answered correctly, which failed and why, and how long each took. It measures availability and speed, not the quality of answers, and the results stay with the model in the library.

![LE CS Agent model tests: 16 models with status, latency, score and response, 13 answered and 3 failed (lab copy, invented data)](assets/le-cs-agent-model-tests.png)

## Saved conversations

Conversations are saved locally and can be reopened, searched by their text, cleared or exported as Markdown.

---

Private code: [le-cs-agent](https://github.com/logicencoder/le-cs-agent)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
