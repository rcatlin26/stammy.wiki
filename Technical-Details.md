Dify is an open-source platform that enables the development of LLM applications. Stammy is maintained through a [deployment](https://app.genai4all.org/signin) of Dify.ai run on Professor Wei Chen's local, private server.
## Setup for a Chatbot like Stammy
Outlined below is the process used to create a chatbot with the same basic functionalities as Stammy:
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
### Enable plugins and add the WebScraper tool
10. Navigate to the "Orchestrate" tab
11. Click the dropdown labeled "Basic Assistant" at the top of the page and change the selection to "Agent Assistant"
12. In the "Tools" box, click "Add"
13. Find the WebScraper tool, and click "Add"
### Enable RAG files from the knowledge base
14. Navigate to the "Orchestrate" tab
15. Find the "Context" box and click "Add"
16. Select all relevant reference knowledge, then click "Add"
### Customize the chatbot
17. Add an instruction prompt

# Knowledge Base (Retrieval-Augmented Generation)
Retrieval-augmented generation is a framework that allows the chatbot to call on specified knowledge when generating a response to a query. This allows the chatbot to fulfill more specific use cases and pull from information that wouldn't otherwise be in the large language model's training data.
## Stammy's Knowledge Base
Stammy has been outfitted with nine pieces of knowledge derived from flyers provided by UConn Stamford:
* Applying to UConn
* FAQs for First-Year Students
* Life at UConn Stamford
* Transfer Student FAQs
* Uconn Stamford Fact Sheet
* Local Eatery Meal Plan
* Student Discounts
* What Makes UConn Stamford Unique
* Visitor Guide
These documents provide valuable Stamford-specific information that the chatbot searches for before using plugins like the webscraper or information from its training data.

## Preparing the knowledge
When adding new knowledge to the knowledge base on Dify, it is important to first format the information in a way that can be best interpreted by the bot. With text-based information, here are some important guidelines:
### Formatting guidelines
* 'Chunk' the text as much as you can; separate the information into paragraphs or sections so that each focuses on one distinct, general idea.
* Ensure that chunks are separated in a clear way; Between each chunk should be the same separator, be it a new line or a specific character / set of characters. When uploading the knowledge to Dify, you will specify the separator on which chunks should be distinguished (Stammy's knowledge base uses '-.-' as a separator).
* If possible, use markdown format for the information contained in the knowledge base, as LLMs tend to interpret this the best.
* Save the files in a clean text file format such as .md .txt, or .docx.
## Planning knowledge groupings
If multiple files relate to one overarching topic, they can be combined into one piece of knowledge. Consider which files relate to which topics, but keep in mind that more specificity tends to help the bot parse through knowledge. For Stammy, we created one piece of knowledge for each file/flyer.
## Uploading knowledge to Dify
The following steps were taken to add knowledge to Stammy's knowledge base:
### Upload file(s)
1. Navigate to the "Knowledge" tab and click "Create Knowledge"
2. Upload your file(s) in the "Upload text file" box, then click "next"
### Processing the knowledge
3. In the "Chunk settings" box, change the selection from automatic to custom
