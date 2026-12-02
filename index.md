---
layout: landing
---

# mbot: A Starter Project for AI Chatbots

mbot is an open-source starter project for developers building AI-powered
chatbot applications. It pairs a `SvelteKit` frontend with a `FastAPI` backend
and works with any OpenAI-compatible Chat Completions provider — OpenAI,
DeepSeek, Google Gemini, and many other services. Switching providers means
changing the base URL, API key, and model name, not the application code.

**What's included:**

*   **`SvelteKit` frontend**: A modern, fast, and component-based UI.
*   **`FastAPI` backend**: Streaming chat responses with per-user saved history.
*   **Provider-flexible**: Any OpenAI-compatible Chat Completions API works.
*   **Firebase Authentication**: Secure Google sign-in for every user.
*   **Saved chat history**: Resume, replay, or delete conversations stored in SQLite.
*   **Opt-in agent example**: Tool calling with the OpenAI Agents SDK.
*   **First-run setup**: An in-app `/setup` page checks your environment and links
    to the Firebase and provider steps.

**Get Started**

1.  Clone the [GitHub repository](https://github.com/mthomason/mbot).
2.  Paste the [Quick Start prompt](https://mbot-docs.everydayapps.com/#quick-start)
    into a coding agent, or follow the
    [setup documentation](https://mbot-docs.everydayapps.com/#getting-started).
3.  Open `http://localhost:5173/setup` to finish your provider and Firebase
    credentials.

**Documentation**

Setup, configuration, and usage live in the
[documentation](https://mbot-docs.everydayapps.com), including
[provider compatibility](https://mbot-docs.everydayapps.com/#provider-compatibility),
[environment variables](https://mbot-docs.everydayapps.com/#environment-variables),
[chat history](https://mbot-docs.everydayapps.com/#chat-history), and the
[agent example](https://mbot-docs.everydayapps.com/#agent-example).

**License**

mbot is released under the **MIT License**, giving you the freedom to use,
modify, and distribute it in your own projects.

**See it in Action**

Here is a quick preview of the mbot interface:

![mbot preview animation](assets/images/mbot_preview.gif)
