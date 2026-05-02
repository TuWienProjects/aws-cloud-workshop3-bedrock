# Lab F-5: Temperature

**Lab introduction:**
This lab explores the temperature parameter, which controls the creativity and randomness of model outputs. You will see how changing temperature affects the consistency and diversity of responses.

**Goal:** Understand and experiment with the temperature parameter in model inference.

**What you will learn:**
- What temperature is and how it affects model output
- How to use temperature for deterministic vs. creative results

**Concept:**
Temperature controls the randomness of the model's output. Lower values (e.g., 0.0) make the output more deterministic, while higher values (e.g., 1.0) increase creativity and variability.

### Example Script
```python
# Import required libraries
import sys
import boto3

session = boto3.Session()
bedrock = session.client(service_name='bedrock-runtime')

def get_text_response(prompt, temperature):
    message = { "role": "user", "content": [ { "text": prompt } ] }
    response = bedrock.converse(
        modelId="us.amazon.titan-text-express-v1:0",
        messages=[message],
        inferenceConfig={"maxTokens": 2000, "temperature": temperature}
    )
    return response['output']['message']['content'][0]['text']

# Run the prompt three times to see variability
for i in range(3):
    response = get_text_response(sys.argv[1], float(sys.argv[2]))
    print(response, end='\n\n')
```
**How to run:**
```sh
# Deterministic (same output each time):
python3 temperature.py "Write a haiku about a long journey. Skip the preamble:" 0.0
# Creative (different outputs):
python3 temperature.py "Write a haiku about a long journey. Skip the preamble:" 1.0
```
**Expected Output:**
- With temperature 0.0: The same haiku is printed three times.
- With temperature 1.0: Three different haikus are printed.

**Key Takeaways:**
- Temperature is a powerful way to control model behavior
- Use low values for consistency, high values for creativity

**Congratulations!**
You have mastered the temperature parameter in model inference.
