![AI-assisted security research lab banner](assets/banner.svg)

# AI-Assisted Security Research Lab

![OpenCode](https://img.shields.io/badge/AI_assistant-OpenCode-246B91) ![Burp Suite](https://img.shields.io/badge/Web_security-Burp_Suite-EE7B27) ![MCP](https://img.shields.io/badge/Integration-Model_Context_Protocol-087F8C) ![HTTP](https://img.shields.io/badge/Analysis-HTTP-146257)

## Overview

This personal learning lab explores AI-assisted application security analysis through a human-led workflow. It brings together web traffic review, AI-supported analysis and evidence-based documentation in an authorized research setting.

The project includes environment setup notes, a documented approach to reviewing HTTP traffic, prompting principles and lessons learned. Its focus is the practical relationship between security tooling, AI assistance and human judgment.

## Project objectives

- Understand application behavior through HTTP requests, responses and session context.
- Explore how AI can organize captured traffic and help frame security questions.
- Develop a workflow grounded in scope, evidence and careful documentation.
- Strengthen human review of AI-generated observations and conclusions.

## Technologies and references

| Component | Role in the lab |
| --- | --- |
| **OpenCode** | AI assistant for working with security analysis context. |
| **Burp Suite** | Web proxy and HTTP history for understanding application traffic. |
| **Model Context Protocol (MCP)** | Integration layer explored to connect OpenCode with Burp Suite. |
| **Claude-BugHunter** | External reference for security methodology and structured reasoning. |
| **PayloadsAllTheThings** | External application security reference consulted for learning. |

The project documents a lab setup and methodology; the third-party tools and references are separate projects.

## Role of artificial intelligence

AI helps structure traffic observations, summarize context and formulate hypotheses for review. The researcher defines the scope, evaluates evidence and makes the final judgment. AI-generated suggestions require verification, and prompt instructions alone do not guarantee that a tool will enforce the intended boundaries.

## Key learnings

- Application context and normal behavior are essential to interpreting security observations.
- A suspicious signal is a starting point for analysis, not proof of impact.
- Clear scope, privacy boundaries and stopping conditions support responsible work.
- Useful documentation separates observed evidence, hypotheses and conclusions.

## Repository structure

```text
README.md                  Project overview
assets/banner.svg          Project banner
Setup/                     Lab configuration and external reference notes
notes/                     Workflow, prompting principles and lessons learned
```

## Ethical use

Use security tools only on systems you own or are explicitly authorized to assess, within the agreed scope. Protect credentials, personal information and third-party data, and follow applicable disclosure policies. This learning project does not claim verified findings or benchmark results.
