![AI-assisted security research lab banner](assets/banner.svg)

# AI-Assisted Security Research Lab

![Application Security](https://img.shields.io/badge/Application-Security-087F8C) ![Artificial Intelligence](https://img.shields.io/badge/Artificial-Intelligence-2563EB) ![Security Research](https://img.shields.io/badge/Security-Research-146257) ![Documentation](https://img.shields.io/badge/Focus-Documentation-475569)

## Overview

A personal learning lab exploring how AI can support human-led application security analysis. The repository documents an environment and working principles for reviewing web traffic, assessing evidence and recording lessons from authorized security research.

This is a collection of setup and learning notes, not a standalone security product or an autonomous vulnerability discovery system. It does not present verified vulnerability findings or performance measurements.

## Learning objectives

- Understand the role of HTTP traffic and application context in security analysis.
- Explore AI-assisted organization and interpretation of existing observations.
- Apply human judgment to hypotheses, evidence, impact and limitations.
- Develop clear scope, data-handling and responsible documentation practices.

## Concepts and tools

The notes describe OpenCode as an AI assistant, Burp Suite as a web traffic analysis tool, and a Burp MCP integration connecting the two. They also discuss Claude-BugHunter as a methodology reference and PayloadsAllTheThings as a security reference. These are third-party tools and resources; they are not included in this repository.

## Role of AI

AI supports the organization and interpretation of information for a human reviewer. Its suggestions are hypotheses, not verified findings. A person remains responsible for scope, decisions, evidence assessment and any conclusions. Instructions alone do not guarantee that an AI tool or integration will enforce the intended restrictions.

## Project documentation

The repository contains notes on the lab environment, workflow design, prompting principles and lessons learned. The material describes an exploratory setup; it does not establish that the integration has been independently reproduced in every environment.

```text
README.md                  Project overview
assets/banner.svg          Project banner
Setup/                     Environment and reference notes
notes/                     Workflow, prompting and learning notes
```

## Key takeaways

Evidence and context matter more than confident-sounding AI output. Scope, privacy and human review should guide the analysis, while observations and confirmed conclusions should remain clearly distinguished.

## Ethical and responsible use

Use security tools only on systems you own or are explicitly authorized to assess, within the relevant scope and rules. Protect credentials, personal information and third-party data, and follow applicable disclosure policies when reporting confirmed issues.
