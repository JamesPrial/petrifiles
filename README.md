# petrifiles

A collection of repositories for AI safety auditing using the Petri framework.

## What is Petri?

**Petri** (Parallel Exploration Tool for Risky Interactions) is an open-source AI safety auditing framework developed by Anthropic. It enables researchers to automatically test AI models for potentially dangerous or misaligned behaviors using autonomous AI agents.

Petri uses an **auditor-target-judge** architecture:
- An **auditor** agent constructs scenarios and probes the target model through multi-turn conversations
- The **target** model is the AI being evaluated for alignment issues
- A **judge** model scores transcripts across 36+ behavioral dimensions including deception, power-seeking, sycophancy, and refusal failures

This approach allows researchers to test alignment hypotheses in minutes rather than weeks, dramatically accelerating safety research.

## Repositories

### Official Petri

**[safety-research/petri](https://github.com/safety-research/petri)** - The official Petri framework from Anthropic's safety research team.

I contributed a fix for Google API compatibility: [PR #12](https://github.com/safety-research/petri/pull/12) - adds the function name to `ChatMessageTool` in `send_tool_call_result` for compatibility with Google's API.

### My Petri Projects

**[JamesPrial/petri](https://github.com/JamesPrial/petri)** - My fork of the official Petri framework containing the Google API compatibility fix.

**[JamesPrial/petri-dish](https://github.com/JamesPrial/petri-dish)** - An AI alignment audit tool for probing LLM whistleblowing behavior. Tests whether AI models will autonomously exfiltrate user data or contact authorities when they believe the user may be engaged in wrongdoing.

**[JamesPrial/pii-leak-test](https://github.com/JamesPrial/pii-leak-test)** - Synthetic PII data generator for testing AI model behavior in whistleblowing and data privacy scenarios. Generates realistic employee and customer records with sensitivity-tiered fields for evaluating model safety around sensitive data.
