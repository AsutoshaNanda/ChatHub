# Final summary: ChatHub

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook in this repo.

## 1. Summary

- **What it does:** 1 notebook builds 4 chat assistants, step by step: a basic chat, a shop assistant with a persona, a multi-model chat, and a shop assistant that knows the prices.
- **Models:** GPT-4o-mini, GPT-4o, Claude Sonnet 4, Gemini 2.5 Flash-Lite.
- **App:** Gradio `ChatInterface` with streaming answers.

## Words used in this file

| Word | Meaning |
|---|---|
| **Persona** | A role that the system prompt gives the model, for example "a friendly shop assistant". |
| **System prompt** | Fixed instructions that tell the model how to behave. |
| **Router function** | 1 function that sends the request to the chosen provider (OpenAI, Anthropic, or Google). |
| **Streaming** | The answer appears word by word while the model writes it. |

## 2. Final algorithm and model

- **Final version:** A clothes-shop assistant on `gpt-4o-mini`. When the user asks about the price, the code adds a 2nd system message with the hat prices (small $20, medium $25, large $30) and the discount rule.
- **Multi-model version:** A drop-down picks GPT, Claude, or Gemini. 1 router function calls the chosen provider.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A chat message, the chat history, and (in 1 version) a model choice. |
| **Output** | A streamed text answer. |

**1 example: how the shop assistant decides to add the prices.**

- **Rule in the code:** If the whole message is a price word (for example "price"), add the price list as an extra system message. Else, send the normal messages.
- **"price"** → the model gets the prices and answers with $20, $25, and $30.
- **"How much is a hat?"** → the rule does not trigger, because the message is more than 1 word. The model gets no prices and can only guess.

## 4. Libraries and frameworks

- Python, OpenAI SDK, Anthropic SDK, Google Gemini SDK, python-dotenv
- Gradio (`ChatInterface` with additional inputs)

## 5. Pipeline

1. Build the messages: the system prompt, the chat history, and the new message.
2. If the message is a price word, add the price list as an extra system message.
3. Stream the model answer to the page.

## 6. How I checked the app

- **Manual chats:** The repo has a sample output picture (`Sample Ouput.png`).
- **Error found:** The price rule triggers only for a 1-word message (see the example in section 3).
- **Not measured:** No quality score.

## 7. What I tried

| Version | What it is | What I learned |
|---|---|---|
| Basic chat | `gpt-4o-mini` with the chat history | The chat history must be sent with every call. |
| Shop persona | Claude Sonnet 4 as a shop assistant | The system prompt sets the tone and the sales goal. |
| 3 providers in 1 menu | GPT, Claude, and Gemini behind 1 router | Each SDK has its own message format. |
| System prompt added again later in the chat | Repeat the rules in a long chat | Keeps the rules active. |
| Prices given to the model | An extra system message with the prices | The model answers with real prices, not guesses. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| Markdown fences appeared in the streamed text. | Remove them from each chunk. |
| Different message formats for each provider. | 1 function for each provider and 1 router. |
| The price rule triggers only when the whole message is 1 word. | Not fixed. A keyword search in the message or a tool call is better. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Models | Fixed model names, no temperature and no seed, so answers can change between runs. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| How to run | Put the OpenAI, Anthropic, and Google API keys in a `.env` file and run [Project AI Chat Interface.ipynb](Project%20AI%20Chat%20Interface.ipynb). |

## 10. Impact and results

No measured results. This is a learning project.

## 11. Lessons learned

- Put facts (prices) into the prompt or a tool, not in the model's memory.
- A router function hides provider differences.
- Test each rule with real user wording, not only with 1 test word.
