# Lab F-9: Streamlit

**Lab introduction:**
This lab teaches you how to build a simple interactive web app using Streamlit, a popular Python framework for rapid prototyping. You will create a chat interface that connects to Amazon Bedrock and displays model responses in real time.

**Goal:** Build a simple interactive web app using Streamlit and Amazon Bedrock.

**What you will learn:**
- What Streamlit is and why it's useful for demos
- How to create input and output elements in a web app
- How to connect Streamlit to Bedrock and display model responses

**Concept:**
Streamlit lets you build web apps with just Python code—no need for HTML, CSS, or JavaScript. It's perfect for quickly sharing AI demos and prototypes.

### Example Script
```python
import streamlit as st
import boto3

session = boto3.Session()
bedrock = session.client(service_name='bedrock-runtime')

st.title("Bedrock Chatbot")
prompt = st.text_input("Enter your prompt:")

if st.button("Send"):
    message = { "role": "user", "content": [ { "text": prompt } ] }
    response = bedrock.converse(
        modelId="us.amazon.titan-text-express-v1:0",
        messages=[message],
        inferenceConfig={"maxTokens": 2000}
    )
    st.write(response['output']['message']['content'][0]['text'])
```

**How to run:**
```sh
streamlit run streamlit_chat.py
```

**Expected Output:**
You should see a web page where you can enter prompts and get model responses in real time.

**Troubleshooting:**
- If you get an error about missing modules, install Streamlit with `pip install streamlit`.
- Make sure your AWS credentials and region are set up correctly.
- If you see errors about the Bedrock API, check your permissions and model IDs.

**Key Takeaways:**
- Streamlit makes it easy to build interactive AI apps
- You can quickly prototype and share your work

**Congratulations!**
You have successfully built a Streamlit web app for Amazon Bedrock.
