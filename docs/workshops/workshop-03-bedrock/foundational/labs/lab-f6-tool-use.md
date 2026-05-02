# Lab F-6: Tool Use

**Lab introduction:**
This lab demonstrates how to use the Converse API's tool use (function calling) feature. You will define a tool, let the model request its use, handle the request, and return results. You will also see how to handle errors and pass results back for further processing.

**Goal:** Learn how to use the Converse API's tool use (function calling) feature to let the model request function execution and handle the results.

**What you will learn:**
- What tool use is and why it's important for automation
- How to define tools and pass them to the model
- How to handle tool use requests and return results
- How to handle errors and pass tool results back to the model

**Concept:**
Tool use allows the model to request that your application run a function (like a calculator or database lookup) and return the result. This is the foundation for building agentic workflows and advanced AI assistants.

**Final product:**
You will see the model request a tool, your code execute it, and the result returned to the model. You will also see how to handle errors and get a final response from the model.

### Tool Use Example
```python
# Import required libraries
import boto3, json, math

# Initialize Bedrock client
session = boto3.Session()
bedrock = session.client(service_name='bedrock-runtime')

# Define a tool (cosine function)
tool_list = [
    {
        "toolSpec": {
            "name": "cosine",
            "description": "Calculate the cosine of x.",
            "inputSchema": {
                "json": {
                    "type": "object",
                    "properties": { "x": { "type": "number", "description": "The number to pass to the function." } },
                    "required": ["x"]
                }
            }
        }
    }
]

# Create a user message that triggers tool use
message_list = [ { "role": "user", "content": [ { "text": "What is the cosine of 7?" } ] } ]

# Call the Converse API with tool definitions
response = bedrock.converse(
    modelId="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    messages=message_list,
    inferenceConfig={"maxTokens": 2000},
    toolConfig={"tools": tool_list},
    system=[{"text":"You must only do math by using a tool."}]
)
response_message = response['output']['message']

# Loop through content blocks and call the tool as needed
for content_block in response_message['content']:
    if 'toolUse' in content_block:
        tool_use_block = content_block['toolUse']
        if tool_use_block['name'] == 'cosine':
            tool_result_value = math.cos(tool_use_block['input']['x'])
            print(f"Cosine result: {tool_result_value}")
    elif 'text' in content_block:
        print(content_block['text'])
```
**Expected Output:**
- The model requests the cosine tool, your code computes it, and prints the result.

**Key Takeaways:**
- Tool use enables automation and advanced workflows
- The model can request structured actions, not just text

**Congratulations!**
You have successfully demonstrated tool use with the Amazon Bedrock Converse API.
