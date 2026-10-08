# Workflow

This file explains the general workflow used in this AI-assisted bug hunting lab.

The goal is to use AI as a helper for analysis and organization, while keeping the human tester responsible for validation, decisions, and safety.

---

## 1. Main Idea

The workflow is based on this principle:

```text
AI assists.
Human validates.
Scope controls everything.
```

The AI is useful for:

- organizing HTTP history
- identifying interesting endpoints
- understanding request and response patterns
- suggesting possible vulnerability classes
- helping prioritize manual tests
- summarizing evidence

The AI should not be blindly trusted to:

- confirm vulnerabilities without proof
- send uncontrolled requests
- test out-of-scope targets
- make final security conclusions alone
- replace manual validation

---

## 2. General Workflow

```text
1. Define scope
2. Browse the application manually
3. Capture traffic in Burp Suite
4. Review HTTP history
5. Let the AI assist with analysis
6. Select one hypothesis
7. Validate manually or in controlled mode
8. Compare baseline and modified behavior
9. Decide whether there is real impact
10. Document only confirmed results
```

---

## 3. Step 1: Define Scope

Before testing, the allowed target must be clear.

Scope should include:

- allowed domains
- allowed subdomains
- allowed IPs
- allowed ports
- forbidden areas
- automation rules
- rate limits
- testing restrictions

A simple scope example:

```text
Allowed:
example.com
api.example.com

Not allowed:
admin.example.com
third-party services
external payment providers
DoS testing
brute force
mass scanning
```

If the scope is unclear, testing should not start.

---

## 4. Step 2: Browse Manually

The first step is manual browsing.

The goal is to understand how the application works before testing anything.

Focus on:

- login
- registration
- password reset
- profile
- dashboard
- search
- file upload
- payment or checkout flows
- user settings
- API calls
- admin-like features
- object IDs in requests
- role-based behavior

During this step, Burp Suite captures the traffic.

---

## 5. Step 3: Capture Traffic in Burp

Burp Suite is used as the main source of truth.

The important data comes from:

- request method
- path
- query parameters
- body parameters
- cookies
- authorization headers
- response status
- response body
- redirects
- error messages
- object IDs
- user identifiers

The AI should analyze this captured traffic, not invent endpoints.

---

## 6. Step 4: Passive AI Analysis

In passive mode, the AI only reads existing Burp HTTP history.

The AI can help answer:

```text
What endpoints are interesting?
What parameters look security-sensitive?
Where are object IDs used?
Where is authentication required?
Where are roles or permissions involved?
Which requests should be tested manually?
```

Passive mode is useful because it does not send any request to the target.

This makes it safer for real bug bounty work.

---

## 7. Step 5: Pick One Hypothesis

Testing should be focused.

Instead of testing everything randomly, choose one hypothesis.

Examples:

```text
This endpoint may be vulnerable to IDOR because it uses a numeric object ID.

This search parameter may be vulnerable to SQL injection because it is reflected in an error.

This upload feature may be dangerous because it accepts user-controlled files.

This role parameter may be interesting because it appears in the request body.
```

A good hypothesis includes:

- endpoint
- parameter
- vulnerability class
- reason
- expected secure behavior
- vulnerable behavior to look for

---

## 8. Step 6: Baseline Request

Before modifying anything, capture the normal behavior.

A baseline request answers:

```text
What happens when the request is normal?
```

Useful baseline information:

- status code
- response length
- response body
- user ID
- object ID
- returned data
- cookies
- redirects
- error messages

Without a baseline, it is difficult to prove that a modified request changed anything.

---

## 9. Step 7: Modified Request

After the baseline, send one controlled modification.

Examples:

```text
Change object ID from 10 to 11.

Change role from user to admin.

Change price from 100 to 1.

Add a single quote to a search parameter.

Replace a JWT algorithm or claim only in an authorized lab.

Upload a harmless test file.
```

The goal is not to spam payloads.

The goal is to test one idea clearly.

---

## 10. Step 8: Compare Responses

After testing, compare the baseline and modified response.

Look for differences in:

- status code
- response length
- returned user ID
- returned object ID
- returned sensitive data
- role
- permissions
- error message
- application state
- token content
- redirects

A finding needs evidence.

Example:

```text
Baseline:
User A can access object 10, which belongs to User A.

Modified:
User A can access object 11, which belongs to User B.

Conclusion:
Possible IDOR with cross-user data exposure.
```

---

## 11. Step 9: Decide Impact

Not every strange behavior is a vulnerability.

Weak signals:

```text
500 error
missing header
different response length
generic error message
reflected input without execution
access to your own object
```

Stronger impact:

```text
access to another user's data
modification of another user's object
authentication bypass
privilege escalation
database data extraction
stored script execution
business logic abuse
sensitive file access
```

The workflow should separate:

```text
Interesting behavior
Confirmed weakness
Confirmed vulnerability with impact
```

---

## 12. Step 10: Document Carefully

Only document confirmed behavior.

Good documentation includes:

- affected endpoint
- vulnerability class
- baseline request
- modified request
- observed difference
- impact
- limitations
- remediation idea

Avoid exaggeration.

Do not write:

```text
Critical vulnerability found
```

unless the evidence truly supports it.

Better:

```text
The endpoint allows an authenticated user to access another user's object by changing the object ID.
```

---

## 13. Passive Mode Workflow

Recommended for real targets:

```text
Manual browsing
        ↓
Burp captures traffic
        ↓
AI analyzes HTTP history only
        ↓
AI suggests manual tests
        ↓
Tester validates in Burp Repeater
        ↓
Tester documents confirmed behavior
```

Rules:

- no AI request sending
- no replaying requests
- no fuzzing
- no scanning
- no brute force
- no testing outside scope

---

## 14. Controlled Active Mode Workflow

Recommended only for local labs or explicitly authorized environments:

```text
Burp history
        ↓
AI selects one hypothesis
        ↓
AI sends one baseline request
        ↓
AI sends one modified request
        ↓
AI compares responses
        ↓
AI stops if impact is confirmed
```

Rules:

- exact allowed hosts only
- limited request count
- one hypothesis at a time
- no destructive actions
- no brute force
- no mass enumeration
- no external domains

---

## 15. Role of PayloadsAllTheThings

PayloadsAllTheThings is used only as a reference.

Good use:

```text
The endpoint looks like search.
Check SQL injection methodology.
Pick 1 to 3 relevant payloads.
Test carefully.
```

Bad use:

```text
Run every payload against every parameter.
```

The best payload is the one that answers a specific question.

---

## 16. Role of Claude-BugHunter Skills

Claude-BugHunter skills help organize methodology.

They can guide thinking for areas such as:

- authentication
- sessions
- access control
- APIs
- business logic
- SQL injection
- XSS
- file upload
- reporting

The skill should support the workflow, not replace understanding.

---

## 17. Final Principle

The final principle of this workflow is:

```text
Do not hunt for noise.
Hunt for evidence.
```

A useful AI-assisted workflow should produce:

- better prioritization
- clearer hypotheses
- safer testing
- cleaner evidence
- stronger understanding

It should not produce:

- blind automation
- noisy traffic
- out-of-scope testing
- exaggerated findings
- unsupported conclusions