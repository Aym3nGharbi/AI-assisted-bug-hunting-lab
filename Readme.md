# AI-Assisted Bug Hunting Lab

This repository documents my personal lab setup for AI-assisted web security testing using OpenCode, Burp Suite, Burp MCP, Claude-BugHunter, and PayloadsAllTheThings.

The goal of this project is to explore how an AI agent can support a web security testing workflow while keeping the process controlled, safe, and educational.

This repository focuses on:

- lab setup
- tool integration
- AI-assisted workflow design
- passive analysis methodology
- controlled active testing principles
- safe usage rules
- lessons learned from using AI as a security testing assistant

It does not publish real target findings, sensitive data, private reports, tokens, or my full personal prompts.

---

## What This Project Is

This project is a controlled lab environment for learning how to combine:

- Burp Suite HTTP history
- OpenCode as an AI agent
- Burp MCP as a bridge between Burp and OpenCode
- Claude-BugHunter skills for methodology
- PayloadsAllTheThings as a payload and bypass reference
- authorized practice targets or private local labs

The main idea is:

```text
Burp captures traffic
        ↓
OpenCode analyzes the traffic through Burp MCP
        ↓
Claude-BugHunter skills help guide the methodology
        ↓
PayloadsAllTheThings supports payload research
        ↓
The human tester validates everything manually and safely
```

---

## What This Project Is Not

This is not an autonomous hacking tool.

This is not a scanner replacement.

This is not a collection of bug bounty reports.

This is not a repository of real vulnerabilities.

This is not meant to be used blindly against real targets.

The purpose is to understand how AI can assist a human tester, not replace the tester.

---

## Lab Architecture

```text
OpenCode
   │
   │ MCP
   ▼
MCP Proxy
   │
   │ SSE
   ▼
Burp MCP Server
   │
   ▼
Burp Suite
   │
   ▼
Authorized target or local lab
```

---

## Tools Used

| Tool | Purpose |
|---|---|
| OpenCode | Terminal-based AI agent |
| Burp Suite | Proxy, HTTP history, and request testing |
| Burp MCP Server | Connects Burp Suite with OpenCode through MCP |
| Claude-BugHunter | Security testing methodology and skills |
| PayloadsAllTheThings | Payloads, bypasses, and testing references |

---

## Workflow Overview

The workflow is based on the idea that AI should help with analysis, prioritization, and methodology, while the human tester stays responsible for validation and decision-making.

General workflow:

```text
Browse the application manually
        ↓
Capture traffic in Burp Suite
        ↓
Let the AI analyze HTTP history
        ↓
Identify interesting endpoints and parameters
        ↓
Generate manual test ideas
        ↓
Validate carefully in Burp Repeater
        ↓
Document only confirmed behavior
```

---

## Testing Modes

### 1. Passive Analysis Mode

In passive mode, the AI only inspects existing Burp HTTP history.

It can help with:

- identifying endpoints
- identifying parameters
- understanding authentication flow
- understanding session behavior
- finding interesting requests
- suggesting possible vulnerability classes
- suggesting manual tests

It should not:

- send requests
- replay requests
- fuzz
- scan
- brute force
- perform active testing automatically

This is the safest mode for real bug bounty work because the AI does not directly touch the target.

---

### 2. Controlled Active Testing Mode

In controlled active mode, the AI may send a small number of limited requests.

This mode should only be used in local labs or explicitly authorized environments.

It can help with:

- sending baseline requests
- sending modified test requests
- comparing responses
- validating one hypothesis at a time
- checking whether a behavior has practical impact

It should not:

- scan
- brute force
- mass enumerate IDs
- perform denial of service
- delete data
- test external domains
- perform destructive actions

The main rule is simple:

```text
Active testing must stay limited, scoped, authorized, and controlled.
```

---

## Prompting Strategy

The exact prompts are not included in this repository because they are part of my personal bug bounty workflow.

However, the general strategy is documented:

```text
1. Define the target and allowed scope clearly.
2. Define whether the mode is passive or active.
3. For passive mode, block all request sending.
4. For active mode, limit requests and allow only authorized targets.
5. Force the AI to test one hypothesis at a time.
6. Require evidence before calling something confirmed.
7. Avoid noisy or destructive behavior.
8. Keep the human tester responsible for validation.
```

A good AI-assisted security prompt should clearly answer:

```text
What is in scope?
What is out of scope?
Can the AI send requests?
How many requests are allowed?
What behavior is forbidden?
What counts as real impact?
What evidence is required?
When should the AI stop?
```

---

## Repository Structure

```text
ai-assisted-bug-hunting-lab/
├── README.md
├── setup/
│   ├── opencode-burp-mcp.md
│   └── payloadsallthethings.md
└── notes/
    ├── workflow.md
    ├── prompting-strategy.md
    └── lessons-learned.md
```

---

## Why I Do Not Publish Full Prompts

The full prompts are not included for two reasons.

First, they are part of my personal methodology and testing workflow.

Second, publishing detailed active testing prompts can encourage unsafe use if someone copies them without understanding scope, authorization, or impact.

Instead, this repository explains the principles behind the prompts:

- keep testing scoped
- prefer passive analysis for real targets
- limit active testing to authorized environments
- avoid automation abuse
- validate everything manually
- document only confirmed evidence

---

## Safety Rules

The most important safety rule is:

```text
Only test applications that I own or am explicitly authorized to test.
```

For real targets, the safer workflow is:

```text
Manual browsing
        ↓
Burp traffic capture
        ↓
Passive AI analysis
        ↓
Manual testing in Burp Repeater
        ↓
Human validation
```

For local labs or authorized environments, controlled active testing may be used with strict limits.

---

## Lessons Learned

Key lessons from building this lab:

- AI can help identify interesting endpoints faster.
- AI is useful for organizing HTTP history.
- Passive analysis is safer for real targets.
- Active testing must be limited and authorized.
- Good prompts need clear scope and stopping rules.
- Error messages alone are not enough to prove impact.
- The tester must understand the vulnerability, not just trust the AI.
- AI should assist the methodology, not replace it.

---

## Disclaimer

This repository is for educational purposes only.

Only test systems that you own or are explicitly authorized to test.

Do not use AI-assisted active testing against real systems without permission, clear scope, and a full understanding of the risks.