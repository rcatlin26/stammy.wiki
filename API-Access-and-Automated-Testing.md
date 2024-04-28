# API Access
Dify provides users with API access to individual chatbots. Technical details and instructions can be found in the "API Access" tab of a chatbot's workspace.

# Automated Testing
Included in this repository are three files that can be utilized to automate the testing of a Dify chatbot.
## input.txt
Add a set of testing queries, separated by line, to be input into the chatbot.
## main.py
Pings the API and runs the test queries from "input.txt" through the chatbot. Returns the chatbot's responses in the "output.txt" file.
- Be sure to retrieve the secret API key for the chatbot from the "API Access" page and include this in the code
## output.txt
Contains the chatbot's responses to test queries.

# CAUTION
Be careful with the automation process of these queries. Each query to premium LLMs like GPT4 incurs a monetary cost; ensure that the script is not testing too many queries or looping through the queries in perpetuity.