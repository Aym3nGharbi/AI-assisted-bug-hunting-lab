# Prompting Strategy

This file explains the prompting strategy used in this AI-assisted bug hunting lab.

The exact prompts are not published because they are part of my personal testing workflow.  
Instead, this file documents the principles behind them.

---

## 1. Main Goal

The goal of prompting is not to make the AI hack automatically.

The goal is to make the AI behave like a controlled assistant that helps with:

- understanding HTTP traffic
- organizing endpoints
- identifying interesting parameters
- suggesting vulnerability hypotheses
- prioritizing manual tests
- keeping testing inside scope
- avoiding noisy or dangerous behavior

The human tester remains responsible for validation and final decisions.

---

## 2. Why Prompt Design Matters

Without clear instructions, an AI agent may:

- suggest noisy tests
- assume impact without evidence
- repeat weak findings
- ignore scope
- give generic advice
- overstate results
- miss important authorization rules

A good prompt should define:

```text
What the AI can do
What the AI cannot do
What is in scope
What is out of scope
What counts as evidence
What counts as impact
When the AI should stop
```

---

## 3. Two Main Prompt Modes

The workflow uses two main modes:

```text
Passive Analysis Mode
Controlled Active Testing Mode
```

These two modes should never be confused.

---

## 4. Passive Analysis Mode

Passive mode means the AI only reads existing Burp HTTP history.

It should not send any request.

This mode is useful when testing real targets because it reduces risk.

The AI can help with:

- listing endpoints
- identifying parameters
- finding object IDs
- spotting authentication flows
- spotting session handling patterns
- suggesting possible vulnerability classes
- proposing manual tests for Burp Repeater

The AI must not:

- send requests
- replay requests
- fuzz
- scan
- brute force
- test automatically
- touch out-of-scope hosts

---

## 5. Passive Prompt Principles

A passive prompt should include rules such as:

```text
Do not send requests.
Do not replay requests.
Do not fuzz.
Do not scan.
Only inspect existing HTTP history.
Base all observations on evidence.
Ignore hosts outside the allowed scope.
Suggest manual tests only.
```

The output should be practical, not huge.

A good passive output should include:

- in-scope hosts seen
- interesting endpoints
- sensitive parameters
- possible vulnerability classes
- manual test ideas
- expected secure behavior
- vulnerable behavior to look for

---

## 6. Controlled Active Testing Mode

Controlled active mode allows the AI to send a small number of requests.

This should only be used in:

- local labs
- personal practice environments
- explicitly authorized targets
- safe internal test environments

This mode should be limited and strict.

The goal is not to scan everything.

The goal is to validate one hypothesis at a time.

---

## 7. Active Prompt Principles

A controlled active prompt should include rules such as:

```text
Only test the allowed hosts.
Do not touch external domains.
Use a limited number of requests.
Test one hypothesis at a time.
Send a baseline request first.
Send a modified test request second.
Compare the responses.
Stop after confirming one impactful vulnerability.
Do not perform destructive actions.
```

The AI should not:

- brute force
- mass enumerate IDs
- run scanners
- delete data
- perform denial of service
- attack third-party services
- continue testing after confirming impact

---

## 8. Scope Comes First

Every prompt should clearly define scope.

Scope should include:

```text
Allowed hosts
Allowed paths, if needed
Forbidden hosts
Forbidden actions
Testing mode
Automation limits
```

Example structure:

```text
Target:
[authorized target]

Allowed hosts:
[exact allowed hosts]

Mode:
[passive analysis or controlled active testing]

Forbidden:
[actions not allowed]
```

If scope is unclear, the AI should not continue active testing.

---

## 9. Evidence-Based Validation

The AI should not call something confirmed just because it looks suspicious.

Weak evidence:

```text
500 error
different response length
missing security header
generic error message
input reflection
access to the current user's own data
```

Stronger evidence:

```text
access to another user's data
modification of another user's object
authentication bypass
privilege escalation
database output extraction
stored script execution
sensitive file access
business logic abuse
```

A good prompt should force the AI to separate:

```text
Interesting behavior
Confirmed weakness
Confirmed vulnerability with impact
```

---

## 10. Baseline vs Modified Request

A strong testing workflow uses comparison.

The prompt should ask for:

```text
1. Baseline request
2. Modified request
3. Difference between responses
4. Security meaning of the difference
```

Example:

```text
Baseline:
The user accesses their own object and receives 200 OK.

Modified:
The user changes the object ID and receives another user's data.

Conclusion:
The endpoint may be vulnerable to broken object level authorization.
```

Without comparison, evidence is weak.

---

## 11. One Hypothesis at a Time

The AI should not test many ideas randomly.

A better approach:

```text
Pick one endpoint.
Pick one parameter.
Pick one vulnerability class.
Test one clear hypothesis.
Analyze the result.
Then decide whether to continue.
```

This makes testing:

- safer
- cleaner
- easier to document
- easier to understand
- less noisy

---

## 12. Practical Impact Requirement

A useful prompt should require practical impact.

The AI should avoid stopping at weak observations.

For example:

```text
SQL error alone is not enough.
Reflection alone is not enough.
200 OK alone is not enough.
A changed response length alone is not enough.
Access to your own account object is not enough.
```

Better proof:

```text
SQL injection extracts database output.
XSS executes in the browser.
IDOR exposes another user's data.
Business logic changes balance, price, order, or permission.
Authentication bypass creates a valid unauthorized session.
```

---

## 13. Output Format Matters

A clear output format keeps the AI focused.

Useful output fields:

```text
Selected hypothesis
Affected endpoint
Reason for testing
Baseline request
Modified request
Observed difference
Result
Impact
Evidence
Next step
```

For passive mode, useful fields are:

```text
Interesting endpoint
Parameter
Why it matters
Possible vulnerability class
Manual test to try
Expected secure behavior
Vulnerable behavior to look for
Confidence level
```

---

## 14. Using PayloadsAllTheThings in Prompts

PayloadsAllTheThings should be used as a reference only.

Good instruction:

```text
Use PayloadsAllTheThings only to choose 1 to 3 relevant payloads for the selected vulnerability class.
```

Bad instruction:

```text
Use all payloads from PayloadsAllTheThings against this target.
```

The prompt should prevent payload spraying.

Payloads should be:

- relevant
- small in number
- based on evidence
- tied to a specific hypothesis

---

## 15. Using Claude-BugHunter Skills in Prompts

Claude-BugHunter skills should guide methodology.

They can help with:

- access control testing
- authentication testing
- API testing
- business logic testing
- session testing
- injection testing
- reporting structure

The prompt should tell the AI to use skills as guidance, not as permission to perform unsafe actions.

---

## 16. What I Keep Private

I do not publish my exact full prompts.

Private prompt details may include:

- exact decision logic
- detailed prioritization rules
- active testing structure
- specific output constraints
- personal testing style
- workflow improvements based on practice

These are part of my personal bug bounty methodology.

---

## 17. What I Publish Instead

Instead of publishing full prompts, this repository explains:

- the lab architecture
- the workflow principles
- passive vs active testing
- safe prompt design
- scope control
- evidence requirements
- lessons learned

This keeps the repository useful without exposing the full private workflow.

---

## 18. Final Principle

The most important prompting principle is:

```text
The AI should reduce confusion, not increase risk.
```

A good prompt makes the AI:

- scoped
- careful
- evidence-based
- non-destructive
- practical
- useful to the human tester

A bad prompt makes the AI:

- noisy
- overconfident
- unsafe
- vague
- out of scope
- hard to validate