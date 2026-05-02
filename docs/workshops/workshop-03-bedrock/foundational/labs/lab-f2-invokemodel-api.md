# Lab F-2: InvokeModel API

**Lab introduction:**
In this lab, you will make your first API call to Amazon Bedrock using Python and Boto3. You will write a script to send a prompt to a foundation model and print the response.

**Goal:** Make your first API call to Amazon Bedrock and print the model's response.

**What you will learn:**
- How to use Boto3 to call Bedrock
- How to send a prompt and receive a response

**Concept:**
The InvokeModel API lets you send prompts to foundation models and receive generated responses programmatically.

### Example Script
```python
# Import required libraries
import boto3

session = boto3.Session()
bedrock = session.client(service_name='bedrock-runtime')

prompt = "What is the largest city in New Hampshire?"
message = { "role": "user", "content": [ { "text": prompt } ] }

response = bedrock.converse(
    modelId="us.amazon.titan-text-express-v1:0",
    messages=[message],
    inferenceConfig={"maxTokens": 2000}
)
print(response['output']['message']['content'][0]['text'])
```

**How to run:**
```sh
python3 bedrock_api.py
```

**Expected Output:**
You should see the output "The largest city in New Hampshire is Manchester." in your terminal.

**Troubleshooting:**
- If you get errors, check your AWS credentials, region, and permissions.
- Ensure your Python environment and dependencies are set up as described in the setup section.

**Key Takeaways:**
- You can programmatically interact with Bedrock models using Python and Boto3.

**Congratulations!**
You have completed your first Bedrock API call. Continue to the next lab to learn about the Converse API.
