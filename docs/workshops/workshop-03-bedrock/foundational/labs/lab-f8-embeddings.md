# Lab F-8: Embeddings

**Lab introduction:**
This lab teaches you how to generate and use text embeddings with Amazon Bedrock for semantic search and similarity. You will generate embeddings for different sentences and compare their similarity.

**Goal:** Learn how to generate and use text embeddings with Amazon Bedrock for semantic search and similarity.

**What you will learn:**
- What embeddings are and why they matter
- How to generate embeddings using Bedrock
- How to compare embeddings for similarity

**Concept:**
Embeddings are high-dimensional vectors that represent the meaning of text. You can use them for search, clustering, and more.

**Final product:**
You will see a similarity score between two sentences, showing how closely related their meanings are.

### Example Script
```python
# Import required libraries
import boto3
import numpy as np

session = boto3.Session()
bedrock = session.client(service_name='bedrock-runtime')

def get_embedding(text):
    response = bedrock.invoke_model(
        modelId="amazon.titan-embed-text-v1",
        body={"inputText": text}
    )
    return response['embedding']

emb1 = get_embedding("The cat sat on the mat.")
emb2 = get_embedding("A dog lay on the rug.")

def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

sim = cosine_similarity(np.array(emb1), np.array(emb2))
print(f"Similarity: {sim}")
```
**Expected Output:**
You should see a similarity score between 0 and 1.

**Key Takeaways:**
- Embeddings let you measure semantic similarity between texts
- Useful for search, clustering, and more

**Congratulations!**
You have successfully generated and compared text embeddings with Amazon Bedrock.
