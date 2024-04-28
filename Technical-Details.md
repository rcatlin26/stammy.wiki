Dify is an open-source platform that enables the development of LLM applications. Stammy is maintained through a [deployment](https://app.genai4all.org/signin) of Dify.ai run on Professor Wei Chen's local, private server.
## Setup for a Chatbot like Stammy
Outlined below is the process used to create a chatbot with the same basic functionalities as Stammy:
### Create a new bot
1. Sign in to the platform
2. Navigate to the "Studio" tab
3. Click "Create from Blank"
4. Select the "Agent" option and enter a name for the chatbot
5. Click "Create"
### Configure the LLM
6. Navigate to the bot's "Orchestrate" tab
7. Click the model (e.g. "gpt-3.5-turbo-1106") box found in the top right
8. Find and select the latest version of GPT4 ("gpt-4-0125-preview" as of 4/6/2024)
9. In the same "Model" window, click the dropdown labeled "Load Presents" and select "Balanced"
### Enable plugins and add the WebScraper tool
10. Navigate to the "Orchestrate" tab
11. In the "Tools" box, click "Add"
12. Find the WebScraper tool, and click "Add"
### Enable RAG files from the knowledge base
13. Navigate to the "Orchestrate" tab
14. Find the "Context" box and click "Add"
15. Select all relevant reference knowledge, then click "Add"
### Add an introductory message (optional)
16. Navigate to the "Orchestrate" tab
17. Click "ADD FEATURE" at the bottom of the page
18. Enable "Conversation remakers"
19. Close the pop-up window
20. Click "Write opener" in the "Conversation Opener" box and type a message
21. Click "Save"
### Customize the chatbot
22. Add an instruction prompt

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

## Preparing the Knowledge
When adding new knowledge to the knowledge base on Dify, it is important to first format the information in a way that can be best interpreted by the bot. With text-based information, here are some important guidelines:
### Formatting guidelines
* 'Chunk' the text as much as you can; separate the information into paragraphs or sections so that each focuses on one distinct, general idea.
* Ensure that chunks are separated in a clear way; Between each chunk should be the same separator, be it a new line or a specific character / set of characters. When uploading the knowledge to Dify, you will specify the separator on which chunks should be distinguished (Stammy's knowledge base uses '-.-' as a separator).
* If possible, use markdown format for the information contained in the knowledge base, as LLMs tend to interpret this the best.
* Save the files in a clean text file format such as .md .txt, or .docx.
### Planning knowledge groupings
If multiple files relate to one overarching topic, they can be combined into one piece of knowledge. Consider which files relate to which topics, but keep in mind that more specificity tends to help the bot parse through knowledge. For Stammy, we created one piece of knowledge for each file/flyer.

## Uploading Knowledge to Dify
The following steps were taken to add knowledge to Stammy's knowledge base:
### Upload file(s)
1. Navigate to the "Knowledge" tab and click "Create Knowledge"
2. Upload your file(s) in the "Upload text file" box, then click "next"
### Process the knowledge
3. In the "Chunk settings" box, change the selection from "Automatic" to "Custom"
    - Input the separator character(s) you used to distinguish between your chunks in the "Segment identifier" box
    - Set the "Maximum chunk length" to a number of characters that _at least_ encapsulates your largest chunk within the uploaded document(s)
    - Set the "Chunk overlap" to 10-15% of the "Maximum chunk length"
    - Configure the text preprocessing rules as you see fit
    - Click "Confirm & Preview"
4. Set the "Index mode" to "High Quality"
5. Set the "Retrieval setting" to "Hybrid Search"
    - Choose a "Rerank Model" for the hybrid search method
        - Requires the configuration of a third-party rerank model API (Stammy uses a model from Cohere)
6. At the bottom of the page, click "Save & Process"
7. Click "Go to document"
### Clarify the knowledge
8. On the left side of the screen, switch to the "Settings" tab
9. Change the "Knowledge Name" to something accurate to the knowledge
10. Create a "Knowledge description"; details on how to write a good description can be found in the [Dify documentation](https://docs.dify.ai/features/datasets#how-to-write-a-good-dataset-description)
11. Scroll to the bottom of the page and click "Save"
### Enable knowledge for the chatbot
12. Repeat steps 1-11 for all knowledge you wish to upload
13. Navigate to the "Studio" tab and click on your chatbot
14. In the "Context" box, click "Add"
15. Select all of the knowledge you want your chatbot to reference, then click "Add"

# Instruction Prompt (Prompt Engineering)
The instruction prompt is a crucial element in shaping how the chatbot interacts with users. It acts as the initial guide for the LLM, setting the tone and focus of the conversation.

## Crafting an Effective Instruction Prompt

### Use Optimal Formatting
Utilize markdown formatting. LLMs tend to interpret this format of text organization very well.

### Define the Chatbot's Role
Determine the primary function of your chatbot. For Stammy, as it's centered around providing information related to UConn Stamford, the role might be "informative guide."

### Tailor the Language and Tone
Choose language and tone that reflects the brand or institution the chatbot represents. For a university setting, a friendly yet professional tone might be most appropriate.

### Include User Interaction Guidelines
Specify how users should interact with the chatbot. This can include instructions on how to phrase questions or commands to get the best responses.

### Provide Examples
Offer example queries to help users understand the types of questions they can ask. This is particularly helpful in educational settings where users might seek specific information.

### Focus on User Needs
Consider the typical user's needs and tailor the prompt to address these directly. For Stammy, this might involve highlighting key topics like application processes, campus life, and student services.

## Implementing the Instruction Prompt

### Add to the Chatbot
1. Navigate to your chatbot in the Dify "Studio" tab.
2. Go to the "Instruction Prompt" box within the bot's setup page.
3. Enter your crafted instruction prompt.

### Test and Iterate
- After adding the prompt, conduct tests with different user queries to see how the chatbot responds. Pay attention to the relevance and clarity of the chatbot's responses.
- Use feedback to refine the instruction prompt. Making adjustments based on user interactions can significantly improve the chatbot's effectiveness.

### Continuous Updates
- Periodically update the instruction prompt based on changes to the chatbot's knowledge base or shifts in user needs. Keeping the instruction prompt relevant is key to maintaining an effective user interaction.

By following these steps and focusing on a well-crafted instruction prompt, you'll set a strong foundation for your chatbot's interactions, ensuring that it effectively meets the needs of its users and represents its institution appropriately.

## Stammy's Instruction Prompt
Stammy's instruction prompt contains a high level of detail, and is broken down into sections for clarity.

### Role
A short, high-level overview of the chatbot's name and role.

### Tools
Explains to the chatbot that it has access to the webscraper tool and how to utilize it. Specifies the URLs which Stammy is supposed to access for information. 

### Workflow
Describes the way and order in which Stammy is supposed to operate. Broken up into steps:
- Conversation Opener - Explains the introductory message and how Stammy is supposed to utilize the user's response to inform later answers.
- Answering Questions - Describes to Stammy that it should first search the knowledge base for answers, then try the webscraper. Explains what to do if an answer cannot be found.

### Guidelines
Outlines further guidelines which Stammy should follow in its operations, such as:
- Limiting Stammy to only answer questions regarding UConn and UConn Stamford; it should not answer general queries that one might ask ChatGPT.
- Encouraging Stammy to be thorough in its search for knowledge and webscraping. This improved the performance and success rate of Stammy substantially.
- Discouraging Stammy from providing information about graduate programs; the UConn Stamford admissions office only deals with undergraduate programs.
This section is ideal for making quick and specific alterations to Stammy.

### Relevant Information
Good for hard-coding in details that Stammu can easily access and accurately convey. Currently contains the contact information for UConn Stamford Admissions.