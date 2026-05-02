# Lab F-7: Streaming API

**Lab introduction:**
This lab shows you how to use Bedrock's streaming API to get responses in real time, improving user experience for chat and interactive applications.

**Goal:** Learn how to use Bedrock's streaming API to get responses in real time.

**What you will learn:**
- What streaming is and why it's useful
- How to process model output as it arrives
- How to build responsive apps with streaming

**Concept:**
Streaming lets you display the model's output as it's generated, instead of waiting for the full response. This is especially useful for chatbots and apps where fast feedback is important.

### Example Script
```python
# Import required libraries
import boto3

# Define a callback to handle each chunk
def chunk_handler(chunk):
    print(chunk, end='')

# Function to call the streaming API
def get_streaming_response(prompt, streaming_callback):
    session = boto3.Session()
    bedrock = session.client(service_name='bedrock-runtime')
    message = { "role": "user", "content": [ { "text": prompt } ] }
    response = bedrock.converse_stream(
        modelId="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
        messages=[message],
        inferenceConfig={"maxTokens": 2000},
    )
    stream = response.get('stream')
    for event in stream:
        if "contentBlockDelta" in event:
            streaming_callback(event['contentBlockDelta']['delta']['text'])

# Example usage
prompt = "Tell me a story about two puppies and two kittens who became best friends:"
get_streaming_response(prompt, chunk_handler)
print("\n")
```
**Expected Output:**
- The story will appear in the terminal as it's generated, word by word or phrase by phrase.

**Key Takeaways:**
- Streaming improves user experience for interactive apps
- You can process and display output as soon as it's available

**Congratulations!**
You have successfully implemented streaming with the Amazon Bedrock API.
