# Final summary: ChatHub

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook in this repo.

## 1. Summary

- **What it does:** 1 notebook builds 4 chat assistants, step by step. They are a basic chat, a shop assistant with a persona, a multi-model chat, and a shop assistant that knows the prices.
- **Models:** GPT-4o-mini, GPT-4o, Claude Sonnet 4, Gemini 2.5 Flash-Lite.
- **App:** Gradio `ChatInterface` with streaming answers.

## 2. Final algorithm and model

- **Final version:** A clothes-shop assistant on `gpt-4o-mini`. When the user asks about price, the code adds a second system message with the hat prices (small 20$, medium 25$, large 30$) and the discount rule.
- **Multi-model version:** A drop-down picks GPT, Claude or Gemini. 1 router function calls the chosen provider.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A chat message, the chat history, and (in 1 version) a model choice. |
| **Output** | A streamed text answer. |

## 4. Libraries and frameworks

- Python, OpenAI SDK, Anthropic SDK, Google Gemini SDK, python-dotenv
- Gradio (`ChatInterface` with additional inputs)

## 5. Pipeline

1. Build the messages: system prompt, chat history, new message.
2. If the message is a price word, add the price list as an extra system message.
3. Stream the model answer to the page.

## 6. What I tried

| Version | What it taught me |
|---|---|
| Basic chat (`gpt-4o-mini`) | The chat history must be sent with every call. |
| Shop persona (Claude Sonnet 4) | The system prompt sets the tone and the sales goal. |
| 3 providers in 1 menu | Each SDK has its own message format. |
| System prompt added again later in the chat | Keeps the rules active in a long chat. |
| Prices given to the model | The model answers with real prices, not guesses. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| Markdown fences appeared in the streamed text. | Remove them from each chunk. |
| Different message formats for each provider. | 1 function for each provider and 1 router. |
| The price rule triggers only when the whole message is 1 word, for example "price". | Not fixed. A keyword search in the message or a tool call is better. |

## 8. My own contribution

All commits in this repo are mine.

## 9. Impact and results

No measured results. This is a learning project.

## 10. Lessons learned

- Put facts (prices) into the prompt or a tool, not in the model's memory.
- A router function hides provider differences.
