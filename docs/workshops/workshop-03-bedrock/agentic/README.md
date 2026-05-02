# Agentic Track

This track focuses on the concepts and implementation patterns behind agentic applications. It builds on the Bedrock fundamentals and introduces the structures that let large language models reason over tools, messages, schemas, and structured outputs.

## What You Will Learn

In this track, you will learn:

- What agents and agentic applications are
- How messages, roles, and content blocks work in agentic systems
- How tool schemas and decorators shape model behavior
- How to use structured output for reliable data extraction
- How to package agent logic into reusable CLI and demo application patterns

## Prerequisites

Before starting this track, you should already be comfortable with:

- Basic Amazon Bedrock usage
- Python scripting
- Reading and running small code examples
- The foundational concepts covered in the Bedrock track

Recommended starting point:

- [Foundational track](../foundational/README.md)

## Labs Included

- [Lab A-1: Agents and Agentic Applications](./labs/lab-a1-agents.md)
  Learn what agents are, how the agent loop works, and where agentic applications fit in real systems.
- [Lab A-2: Messages and Content Blocks](./labs/lab-a2-messages.md)
  Understand the message structure behind user prompts, tool calls, and tool results.
- [Lab A-3: Tool Schema](./labs/lab-a3-tool-schema.md)
  Learn how JSON schema influences tool quality and reliability.
- [Lab A-4: Tool Function Decorators](./labs/lab-a4-decorators.md)
  Explore how function signatures and annotations become tool definitions.
- [Lab A-5: Structured Output](./labs/lab-a5-structured-output.md)
  Use Pydantic models to define and validate structured LLM output.
- [Lab A-6: Building Agentic Demo Apps](./labs/lab-a6-demo-apps.md)
  Turn agent logic into scripts, CLI tools, chat interfaces, and simple demo apps.

## Shared Reference Material

- [Terminology](../shared/terminology.md)
- [Resources](../shared/resources.md)

## Recommended Order

This track is designed to be read in order because each lab builds on the concepts introduced in the previous one.

1. Start with agents and the agent loop
2. Learn the internal structure of messages and tool interactions
3. Move into tool definition quality and structured output
4. Finish with reusable application and demo patterns

## Outcome

After completing this track, you should be able to explain the mechanics of agentic systems and build small but well-structured agentic applications using Python and the Strands Agents SDK.
