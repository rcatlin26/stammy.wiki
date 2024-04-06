# Overview
Stammy is an artificial intelligence-enabled chatbot that operates as a UConn Stamford admissions officer. It utilizes large language models (LLMs) and retrieval-augmented generation (RAG) through the Dify.ai platform to answer questions specific to UConn and its Stamford campus.

# Dify.ai
Dify is an open-source platform that enables the development of LLM applications. Stammy is maintained through a [deployment](https://app.genai4all.org/signin) of Dify.ai run on Professor Wei Chen's local, private server.
## Creating a Chatbot like Stammy
Outlined below is the process used to create a chatbot with the same basic functionalities as Stammy.
### Create a new bot
1. Sign in to the platform
2. Navigate to the "Studio" tab
3. Click "Create new App"
4. Select the "Assistant" option and enter a name for the chatbot
5. Click "Create"
### Configure the LLM
6. Navigate to the bot's "Orchestrate" tab
7. Click the model (e.g. "gpt-3.5-turbo-1106") box found in the top right
8. Find and select the latest version of GPT4 ("gpt-4-0125-preview" as of 4/6/2024)
9. In the same "Model" window, click the dropdown labeled "Load Presents" and select "Balanced"
### Enable Plugins and Add the WebScraper Tool
10. Navigate to the "Orchestrate" tab
11. Click the dropdown labeled "Basic Assistant" at the top of the page and change the selection to "Agent Assistant"
12. In the "Tools" box, click "Add"
13. Find the WebScraper tool, and click "Add"