# Foundational Track

This track builds the practical foundation for working with Amazon Bedrock. It is intended to give learners the technical context, setup guidance, and hands-on Bedrock API experience needed before moving into more advanced agentic topics.

## What You Will Learn

In this track, you will learn:

- What Amazon Bedrock is and how it fits into generative AI application development
- How to access models through the Bedrock console and APIs
- The difference between `InvokeModel` and `Converse`
- How inference parameters affect model behavior
- How to use streaming responses, embeddings, and Streamlit for simple prototypes

## Environment Setup

This workshop can be followed in either of two ways:

- In a workshop-provided AWS environment
- From your own AWS account and local development setup

If you are running from your own AWS account, make sure you have:

- Access to Amazon Bedrock in your target Region
- Required model access enabled in the Bedrock console
- Python and `boto3` installed
- Permissions to call Bedrock runtime APIs

Typical setup flow:

1. Open the Amazon Bedrock console and confirm model access
2. Set up Python and install dependencies
3. Verify your credentials and region configuration
4. Run a simple Bedrock API test before starting the labs

For shared context, review:

- [Terminology](../shared/terminology.md)
- [Resources](../shared/resources.md)

## Labs Included

- [Lab F-1: Bedrock Introduction](./labs/lab-f1-bedrock-intro.md)
  Learn what Amazon Bedrock provides and how to navigate the console and playground.
- [Lab F-2: InvokeModel API](./labs/lab-f2-invokemodel-api.md)
  Make your first direct Bedrock API call from Python.
- [Lab F-3: Converse API](./labs/lab-f3-converse-api.md)
  Work with structured conversational requests and responses.
- [Lab F-4: Inference Parameters](./labs/lab-f4-inference-parameters.md)
  Explore settings such as output length and response control.
- [Lab F-5: Temperature](./labs/lab-f5-temperature.md)
  See how response variability changes with temperature.
- [Lab F-6: Tool Use](./labs/lab-f6-tool-use.md)
  Understand how models can request external function execution.
- [Lab F-7: Streaming API](./labs/lab-f7-streaming.md)
  Return model output incrementally for better user experience.
- [Lab F-8: Embeddings](./labs/lab-f8-embeddings.md)
  Learn semantic similarity using text embeddings and cosine similarity.
- [Lab F-9: Intro to Streamlit](./labs/lab-f9-streamlit.md)
  Build a simple Python web interface for AI prototyping.

## Recommended Order

For most learners, the best order is:

1. F-1 through F-3 to understand Bedrock basics and calling patterns
2. F-4 through F-7 to understand model behavior and interaction patterns
3. F-8 and F-9 to expand into search-style use cases and quick UI prototyping

## Outcome

After completing this track, you should be comfortable reading and writing basic Bedrock-powered Python examples and ready to continue into the agentic labs.
