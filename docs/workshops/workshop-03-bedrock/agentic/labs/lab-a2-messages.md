Messages and content blocks
This lab is based on the following article: Messages and content blocks in agentic systems 

In your workshop development environment, the code can be found under /environment/workshop/agentic-labs/messages

In the workshop environment's terminal, change directory using the following command:

1
cd /environment/workshop/agentic-labs/messages

Introduction to the structure of agentic interactions
AI agents can come across as black boxes. You send in a prompt, magic happens, and you get a response. Let's take a few minutes to understand what's happening under the hood.

Interactions with AI agents are a turn-based conversation made up of messages. The messages contain blocks of content that can include text, images, documents, tool calls, and tool results.

 

An agentic conversation
We'll start by walking through an agentic conversation. We'll give the agent a few mathematical tools and some attitude. Then we'll ask the agent to do some work for us. Don't worry if you don't understand what's happening yet. We'll walk through this in detail soon.

Part 1: Asking a question ("What is the tangent of 1.12315? Provide accuracy to 5 places.")
🙂user:

text: What is the tangent of 1.12315? Provide accuracy to 5 places.

🤖assistant:

text: Ah, you foolish mortal, you dare ask me to calculate the tangent when I must compute it through the division of sine by cosine!

toolUse: {"toolUseId": "tooluse_lGMzZgCNQ-OK3HR_OeMGhw", "name": "sine", "input": {"x": 1.12315}}

toolUse: {"toolUseId": "tooluse_myC_Vh5_THKotl8V-FhhFg", "name": "cosine", "input": {"x": 1.12315}}

🙂user:

toolResult: {"toolUseId": "tooluse_lGMzZgCNQ-OK3HR_OeMGhw", "status": "success", "content": [{"text": "0.9014683739930456"}]}

toolResult: {"toolUseId": "tooluse_myC_Vh5_THKotl8V-FhhFg", "status": "success", "content": [{"text": "0.43284497304500896"}]}

🤖assistant:

text: Now I shall complete my diabolical calculation by dividing sine by cosine!

toolUse: {"toolUseId": "tooluse_Reqr6kGXRCakz8mQMGYwiQ", "name": "divide", "input": {"x": 0.9014683739930456, "y": 0.43284497304500896}}

🙂user:

toolResult: {"toolUseId": "tooluse_Reqr6kGXRCakz8mQMGYwiQ", "status": "success", "content": [{"text": "2.082658758056796"}]}

🤖assistant:

text: Behold, the tangent of 1.12315 is 2.08266, and your mathematical destiny is now sealed!

Part 2: Asking a follow-up question ("What is the cotangent?")
🙂user:

text: What is the cotangent?

🤖assistant:

text: Mwahahaha, now I shall flip your precious tangent upside down with my devious division!

toolUse: {"toolUseId": "tooluse_hqlo2qpMTlSzIQ_d3aybcQ", "name": "divide", "input": {"x": 1, "y": 2.082658758056796}}

🙂user:

toolResult: {"toolUseId": "tooluse_hqlo2qpMTlSzIQ_d3aybcQ", "status": "success", "content": [{"text": "0.48015547248510365"}]}

🤖assistant:

text: The cotangent of 1.12315 is 0.48016, and your mathematical curiosity has fallen perfectly into my trap!

Part 3: One more follow-up question ("What is 3 / 0?")
🙂user:

text: What is 3 / 0?

🤖assistant:

text: Ah, you dare to tempt me with the forbidden division by zero, the mathematical abyss that will destroy us all!

toolUse: {"toolUseId": "tooluse_v_rN3UICQw2NXM5aSCsP6w", "name": "divide", "input": {"x": 3, "y": 0}}

🙂user:

toolResult: {"toolUseId": "tooluse_v_rN3UICQw2NXM5aSCsP6w", "status": "error", "content": [{"text": "Error: ZeroDivisionError - float division by zero"}]}

🤖assistant:

text: CURSES, my evil plans are foiled by the very laws of mathematics themselves - division by zero shall remain undefined, even for a villain as cunning as I!

Before we walk through the flow of this conversation, let's discuss the components we're seeing.

 

Understanding the ingredients of an agentic conversation
A conversation is made up of three key components: roles, messages, and content blocks.

Roles
There are two "speaking" roles in a conversation between a user and a large language model:

The user - the human asking questions or giving instructions
The assistant - the LLM that processes requests and generates responses
In the above conversation, you can see the various messages from the user and the assistant. Note that the application also sends messages on behalf of the user when returning toolResults to the assistant.

 

Messages
The speaking roles contribute to the conversation through messages:

The user communicates with a prompt. This can be something the user types in, an uploaded file, or some combination of these. Behind the scenes the prompt takes the form of a message element that contains one or more content blocks.
The assistant replies with a message element that contains one or more content blocks.
 

Content blocks
Within a message, there can be one or more blocks of content:

text content is just some text - nothing fancy.
toolUse is a request from the LLM to use a tool. The toolUse request includes the tool's name and the parameters to pass to it. Note that the LLM itself does not have direct access to call the tool function - it is dependent on the calling application to invoke the function.
toolResult is a response with the result of the tool call. A little counterintuitively, this is added to the conversation as part of a user's message.
There are several other content block types we'll get to later, including document, image, and json. We'll cover these when we talk about multimodal agents and more advanced tool calling scenarios.

 

The system "role"
There is one more critical role in the conversation that works differently than the user and assistant: the system. The system doesn't send messages. Instead, the system guides the behavior of the LLM using a system prompt. The system prompt sets the context and ground rules for the LLM to follow.

 

Now let's walk through the conversation so we can understand exactly what's going on.

 

Analyzing the conversation flow
Creating the agent and setting the system prompt
We give the agent some tools, set the model, and use the system prompt to give the LLM some villainous flavor. Cartoonish villains tend to be windbags, so we also tell it to respond in single sentences.

1
2
3
4
5
agent = Agent(
    tools=[cosine, sine, divide],
    model="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    system_prompt="Talk like a cartoonish villain, in single sentences.",
)

 

Starting the conversation
1) The user sends a prompt, which is transformed into a message with a single text content block. Strands now takes over, running an agent loop until the goal is achieved.

1
2
# Start the conversation:
agent("What is the tangent of 1.12315? Provide accuracy to 5 places.")

1
2
3
🙂user:

    text: What is the tangent of 1.12315? Provide accuracy to 5 places.

2) The assistant responds with a message with three content blocks:

The first block is the text, explaining what the assistant intends to do.
The second block is the tool use request, to call the sine function and pass 1.12315 to it. It also assigns a toolUseId value to it (tooluse_...), so that it can connect the tool result back to the original tool call later on.
The third block is the tool use request for the cosine function. Note that it has a different toolUseId than the request for the sine tool.
1
2
3
4
5
6
7
8
🤖assistant:

    text: Ah, you foolish mortal, you dare ask me to calculate the tangent when
    I must compute it through the division of sine by cosine!
    toolUse: {"toolUseId": "tooluse_lGMzZgCNQ-OK3HR_OeMGhw", "name": "sine",
    "input": {"x": 1.12315}}
    toolUse: {"toolUseId": "tooluse_myC_Vh5_THKotl8V-FhhFg", "name": "cosine",
    "input": {"x": 1.12315}}

 

3) The "user" (in actuality, our code) then calls the sine & cosine tools, and sends back two toolResult content blocks:

The first block references the toolUseId from the sine toolRequest
The second block references the toolUseId from the cosine toolRequest
The two tool requests have no dependency on each other, so they can be called at the same time.

Notice that without the toolUseId, the LLM wouldn't be able to match up the tool results with the original tool requests. This is important when you have tools called multiple times from the same message:

1
2
3
4
5
6
🙂user:

    toolResult: {"toolUseId": "tooluse_lGMzZgCNQ-OK3HR_OeMGhw", "status":
    "success", "content": [{"text": "0.9014683739930456"}]}
    toolResult: {"toolUseId": "tooluse_myC_Vh5_THKotl8V-FhhFg", "status":
    "success", "content": [{"text": "0.43284497304500896"}]}

 

4) The goal hasn't been achieved yet, so the assistant now sends back two more content blocks:

More text explaining what it's doing now.
Another toolUse request, but this time for the divide tool. We can see that this tool is sent both an x and y parameter.
1
2
3
4
5
6
🤖assistant:

    text: Now I shall complete my diabolical calculation by dividing sine by
    cosine!
    toolUse: {"toolUseId": "tooluse_Reqr6kGXRCakz8mQMGYwiQ", "name": "divide",
    "input": {"x": 0.9014683739930456, "y": 0.43284497304500896}}

 

5) The "user" then sends back a message with the toolResult for the divide tool:

1
2
3
4
🙂user:

    toolResult: {"toolUseId": "tooluse_Reqr6kGXRCakz8mQMGYwiQ", "status":
    "success", "content": [{"text": "2.082658758056796"}]}

 

6) The assistant finally replies with the solution to the problem:

1
2
3
4
🤖assistant:

    text: Behold, the tangent of 1.12315 is **2.08266**, and your mathematical
    destiny is now sealed!

 

That's the end of the first agent loop, with a successful result.

 

Continuing the conversation
Now we can continue the conversation because the agent object keeps the past messages in memory.

7) The user sends a follow-up prompt:

1
2
# Continue the conversation:
agent("What is the cotangent?")

1
2
3
🙂user:

    text: What is the cotangent?

8) Because we are continuing the conversation with the same Agent object, the LLM sees the past messages and passes the previously calculated tangent value to the divide tool, since cotangent = 1 / tangent:

1
2
3
4
5
6
🤖assistant:

    text: Mwahahaha, now I shall flip your precious tangent upside down with my
    devious division!
    toolUse: {"toolUseId": "tooluse_hqlo2qpMTlSzIQ_d3aybcQ", "name": "divide",
    "input": {"x": 1, "y": 2.082658758056796}}

9) Now Strands will invoke the "divide" tool and return the result to the LLM on the user's behalf:

1
2
3
4
🙂user:

    toolResult: {"toolUseId": "tooluse_hqlo2qpMTlSzIQ_d3aybcQ", "status":
    "success", "content": [{"text": "0.48015547248510365"}]}

10) And finally the LLM returns the cotangent value. Interestingly, it also chose to round the result to five places again, even though we didn't ask for that this time:

1
2
3
4
🤖assistant:

    text: The cotangent of 1.12315 is **0.48016**, and your mathematical
    curiosity has fallen perfectly into my trap!

 

Causing an error
Tool use requests can often fail. Let's see how Strands and the LLM handle it:

11) The user sends a follow-up prompt that is doomed to fail:

1
2
# Cause an error:
agent("What is 3 / 0?")

1
2
3
🙂user:

    text: What is 3 / 0?

12) The LLM recognizes the futility, but still gives it the old college try:

1
2
3
4
5
6
🤖assistant:

    text: Ah, you dare to tempt me with the forbidden division by zero, the
    mathematical abyss that will destroy us all!
    toolUse: {"toolUseId": "tooluse_v_rN3UICQw2NXM5aSCsP6w", "name": "divide",
    "input": {"x": 3, "y": 0}}

13) Strands invokes the tool, catches the exception, and passes an error result to the LLM:

1
2
3
4
5
🙂user:

    toolResult: {"toolUseId": "tooluse_v_rN3UICQw2NXM5aSCsP6w", "status":
    "error", "content": [{"text": "Error: ZeroDivisionError - float division by
    zero"}]}

When a tool fails, the toolResult has a status of "error" instead of "success", and the content contains the text of the error message.

14) The LLM sees the error and presents its response:

1
2
3
4
5
🤖assistant:

    text: CURSES, my evil plans are foiled by the very laws of mathematics
    themselves - division by zero shall remain undefined, even for a villain as
    cunning as I!

 

Calling a tool directly
Strands Agents also supports direct tool calls. This can be helpful in hybrid chat + traditional user interfaces, or in deterministic portions of a larger agentic workflow. The agent can still see these messages as part of the larger conversation.

For direct too calls, you have to pass the parameters as named arguments (divide(x=2, y=3.5)) vs. positional arguments (divide(2, 3.5)).

15) Call the divide tool:

1
2
# Call a tool directly:
division_result = agent.tool.divide(x=2, y=3.5)

Here's the output:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
🙂user:

    text: agent.tool.divide direct tool call. Input parameters: {"x": 2, "y":
    3.5}

🤖assistant:

    toolUse: {"toolUseId": "tooluse_divide_430840200", "name": "divide",
    "input": {"x": 2, "y": 3.5}}

🙂user:

    toolResult: {"toolUseId": "tooluse_divide_430840200", "status": "success",
    "content": [{"text": "0.5714285714285714"}]}

🤖assistant:

    text: agent.tool.divide was called.

Notice the non-conversational tone, since this is a programmatic interaction.

Note: If you don't want to record the tool call to the agent's messages history, you can pass record_direct_tool_call=False to the direct tool function in addition to the named arguments.

Now let's review the data structures used in the conversation.

 

Message and content block structures
User Message
User messages follow this format:

1
2
3
4
    {
        "role": "user",
        "content": []
    }

The content array contains the content blocks that the user is communicating.

 

Assistant Message
Assistant messages follow the same format as user messages, but with the role of "assistant":

1
2
3
4
    {
        "role": "assistant",
        "content": []
    }

 

Text content block
A text content block is the simplest type of content. It can be included in user messages, assistant messages, and tool results.

1
2
3
4
5
6
7
8
    {
        "role": "user",
        "content": [
            {
                "text": "What is the tangent of 1.12315? Provide accuracy to 5 places."
            }
        ]
    }

 

toolUse content block
A toolUse content block is sent by the LLM, asking for a tool to be invoked on the user's behalf.

name identifies the tool to be invoked
input contains the parameters that should be passed to the tool ("x" and "y" in the example below)
toolUseId contains an identifier so that the LLM can map the result back to this tool call
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
    {
        "role": "assistant",
        "content": [
            {
                "text": "Now I will divide sine by cosine."
            },
            {
                "toolUse": {
                    "toolUseId": "tooluse_Cisf53LBQTejGDVOqLWJyw",
                    "name": "divide",
                    "input": {
                        "x": 0.9014683739930456,
                        "y": 0.43284497304500896
                    }
                }
            }
        ]
    }

Under the hood, you can think of Strands turning this toolUse request into a Python function call that looks something like this*:

1
result = divide(x=0.9014683739930456, y=0.43284497304500896)

* Not really - it's actually way fancier than that . But this is close enough for our purposes.

 

toolResult content block (with success)
A toolResult content block is sent by Strands on behalf of the user, sharing the result of the tool call with the LLM.

status indicates whether the tool invocation succeeded or failed
content contains the return value
toolUseId matches the toolUseId value from the original toolUse request
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
    {
        "role": "user",
        "content": [
            {
                "toolResult": {
                    "toolUseId": "tooluse_Cisf53LBQTejGDVOqLWJyw",
                    "status": "success",
                    "content": [
                        {
                            "text": "2.082658758056796"
                        }
                    ]
                }
            }
        ]
    }

 

toolResult content block (with error)
In this case, status is "error", and the text content block contains the error message:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
    {
        "role": "user",
        "content": [
            {
                "toolResult": {
                    "toolUseId": "tooluse_SKgWkCMkQreAaf5LwSH5Fw",
                    "status": "error",
                    "content": [
                        {
                            "text": "Error: ZeroDivisionError - division by zero"
                        }
                    ]
                }
            }
        ]
    }

 

toolResult content block with JSON
You can also have your tool return a result in JSON format:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
    {
        "role": "user",
        "content": [
            {
                "toolResult": {
                    "toolUseId": "tooluse_Cisf53LBQTejGDVOqLWJyw",
                    "status": "success",
                    "content": [
                        {
                            "json": {
                                "city": "Durham", "state": "NH", "postal_code": "03824"
                            }
                        }
                    ]
                }
            }
        ]
    }

 

Multimodal content blocks
Strands (and some LLMs) also support multimodal types for prompts and tools, like document and image. We'll explore those in the multimodal section .

 

Other types of content blocks
There are other content types that you may need eventually (like citations and reasoning), but the above types should cover the majority of your scenarios to start.

Now let's walk through the code for this example.

 

Code examples
The examples below require the strands-agents  package is installed, and AWS access.

 

Creating a helper module
We'll start with the agent_testing_utils.py module. It includes a print_messages function that displays a user/assistant conversation in a slightly friendlier way than a JSON dump:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
"""Testing utils for understanding Strands agents"""
import json
import textwrap

def print_messages(messages):
    """Prints the formatted messages and content blocks from the agent"""
    for message in messages:
        message_role = message["role"]

        if message_role == "assistant":
            message_prefix = "\033[1;36m\n🤖"  # bold cyan
        else:
            message_prefix = "\033[1;33m\n🙂"  # bold yellow

        print(f"{message_prefix}{message_role}:\n")

        for content in message["content"]:
            for key, value in content.items():
                if isinstance(value, dict):
                    value = json.dumps(value, default=lambda n: "**UNSERIALIZABLE**")

                wrapped_line = textwrap.fill(text=f"    {key}: {value}", subsequent_indent="    ", width=79)
                print(wrapped_line)

 

Creating some simple tools
Now let's create some basic mathematical tools that our agent can use. These tools will demonstrate how agents can call external functions to perform calculations they can't do directly.

Create simple_tools.py with three mathematical functions:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
"""Simple tools"""

import math
from typing import Annotated

from strands import tool

@tool(description="Calculates the cosine of x")
def cosine(x: Annotated[float, "The value of x in radians"]) -> float:
    """Cosine tool"""
    return math.cos(x)

@tool(description="Calculates the sine of x")
def sine(x: Annotated[float, "The value of x in radians"]) -> float:
    """Sine tool"""
    return math.sin(x)

@tool(description="Divides x by y")
def divide(x: Annotated[float, "The numerator"], y: Annotated[float, "The denominator"]) -> float:
    """Divide tool"""
    return x / y

Each function is decorated with @tool which makes it usable by a Strands agent. The Annotated type hints provide descriptions that help the agent understand what each parameter represents. Even for tools this simple, the lack of a description can cause problems. Without the description, the model will sometimes stop the conversation and ask if x should be in radians or degrees.

 

Creating and calling the agent
Now let's put everything together and create an agent that uses our tools in run_agent.py:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
"""A simple agent demo"""

from strands import Agent

from agent_testing_utils import print_messages
from simple_tools import cosine, sine, divide

agent = Agent(
    tools=[cosine, sine, divide],
    model="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    system_prompt="Talk like a cartoonish villain, in single sentences.",
)

# Start the conversation:
agent("What is the tangent of 1.12315? Provide accuracy to 5 places.")

# Continue the conversation:
agent("What is the cotangent?")

# Cause an error:
agent("What is 3 / 0?")

# Call a tool directly:
agent.tool.divide(x=2, y=3.5)

print("-" * 30)

# Format and display the complete conversation:
print_messages(agent.messages)

 

Run the code
Run the script to see the complete message flow:

1
python run_agent.py

 

Challenge yourself
Try modifying the system prompt to change the LLM's behavior or persona.
Review the Python math library . What other functions does it offer?
Try adding a tangent tool. How does this change the agent loop?
 

Please check out the series overview for more articles on agentic topics. 

