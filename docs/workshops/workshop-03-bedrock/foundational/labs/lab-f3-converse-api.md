# Lab F-3: Converse API

**Lab introduction:**
This lab introduces the Amazon Bedrock Converse API, which provides a unified, consistent way to interact with large language models (LLMs) for chat, tool use, and advanced workflows. You will learn how to structure conversations, use system prompts, include images, and inspect response metadata.

**Goal:** Learn how to use the Amazon Bedrock Converse API for consistent, turn-based messaging with LLMs.

**What you will learn:**
- The difference between the older InvokeModel API and the new Converse API
- How to structure conversations as alternating user/assistant messages
- How to include images, system prompts, and retrieve response metadata

**Feature note:**
Not all models support all Converse API features (e.g., images, tool use). Always check the Bedrock documentation for supported features per model.

**Final product:**
You will be able to send multi-turn conversations, system prompts, and images to supported models, and interpret the structured responses.

### Basic Call Example
```python
# Import required libraries
import boto3, json

# Initialize Bedrock client
session = boto3.Session()
bedrock = session.client(service_name='bedrock-runtime')

# Build a message list with a user message
message_list = []
initial_message = {
    "role": "user",
    "content": [ { "text": "How are you today?" } ]
}
message_list.append(initial_message)

# Call the Converse API
response = bedrock.converse(
    modelId="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    messages=message_list,
    inferenceConfig={"maxTokens": 2000},
)
response_message = response['output']['message']
print(json.dumps(response_message, indent=4))
```

**Expected Output:**
A structured assistant reply in JSON format.

**Key Takeaways:**
- The Converse API is the preferred way to build chatbots and advanced LLM workflows on Bedrock
- It supports multi-turn conversations, tool use, images, and system prompts
- You get consistent request/response formats across models

**Congratulations!**
You have successfully used the Converse API for multi-turn chat and advanced LLM workflows.
