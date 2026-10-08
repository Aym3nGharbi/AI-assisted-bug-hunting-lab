# PayloadsAllTheThings Setup

This file explains how to install and use PayloadsAllTheThings as a local reference for web security testing.

PayloadsAllTheThings is not a scanner and does not test anything automatically.  
It is a payload and methodology reference that can help during manual testing or controlled AI-assisted testing.

---

## 1. What PayloadsAllTheThings Is

PayloadsAllTheThings is a collection of:

- payloads
- bypass techniques
- vulnerability notes
- exploitation examples
- methodology references

It covers many web security topics, including:

- SQL Injection
- XSS
- SSRF
- Path Traversal
- Command Injection
- File Upload
- JWT
- OAuth
- GraphQL
- IDOR
- Business Logic
- NoSQL Injection
- XXE
- Request Smuggling

The goal is not to copy random payloads blindly.  
The goal is to choose a small number of relevant tests based on the endpoint and vulnerability class.

---

## 2. Clone the Repository

Go to the main workspace:

```bash
cd ~/Bug_Hunter_Assistant
```

Clone the repository:

```bash
git clone https://github.com/swisskyrepo/PayloadsAllTheThings.git
```

Enter the directory:

```bash
cd PayloadsAllTheThings
```

List the folders:

```bash
ls
```

You should see folders such as:

```text
SQL Injection
XSS Injection
Server Side Request Forgery
Directory Traversal
Command Injection
JSON Web Token
Insecure Direct Object References
Business Logic Errors
Upload Insecure Files
GraphQL Injection
NoSQL Injection
XXE Injection
```

---

## 3. Local Path

In this setup, the local path is:

```text
~/Bug_Hunter_Assistant/PayloadsAllTheThings
```

This path can be referenced in OpenCode prompts:

```text
Use my local PayloadsAllTheThings repo as a reference only:
~/Bug_Hunter_Assistant/PayloadsAllTheThings
```

---

## 4. Add Helper Environment Variable

Add a variable to make the repo easier to access:

```bash
grep -qxF 'export PAYLOADS_DIR="$HOME/Bug_Hunter_Assistant/PayloadsAllTheThings"' ~/.zshrc || echo 'export PAYLOADS_DIR="$HOME/Bug_Hunter_Assistant/PayloadsAllTheThings"' >> ~/.zshrc
```

Reload the shell:

```bash
source ~/.zshrc
```

Verify:

```bash
echo $PAYLOADS_DIR
```

Expected output:

```text
/home/aymen/Bug_Hunter_Assistant/PayloadsAllTheThings
```

If your username or path is different, the output will reflect your own path.

---

## 5. Add Search Alias

Add a helper alias for searching inside the repo:

```bash
grep -qxF "alias patt-search='grep -Rni --exclude-dir=.git'" ~/.zshrc || echo "alias patt-search='grep -Rni --exclude-dir=.git'" >> ~/.zshrc
```

Reload:

```bash
source ~/.zshrc
```

Test the alias:

```bash
patt-search "UNION SELECT" "$PAYLOADS_DIR/SQL Injection" | head -20
```

---

## 6. Useful Search Examples

### SQL Injection

```bash
patt-search "UNION SELECT" "$PAYLOADS_DIR/SQL Injection" | head -20
patt-search "ORDER BY" "$PAYLOADS_DIR/SQL Injection" | head -20
patt-search "sqlite_version" "$PAYLOADS_DIR/SQL Injection" | head -20
```

### XSS

```bash
patt-search "alert(1)" "$PAYLOADS_DIR/XSS Injection" | head -20
patt-search "onerror" "$PAYLOADS_DIR/XSS Injection" | head -20
patt-search "svg" "$PAYLOADS_DIR/XSS Injection" | head -20
```

### SSRF

```bash
patt-search "127.0.0.1" "$PAYLOADS_DIR/Server Side Request Forgery" | head -20
patt-search "localhost" "$PAYLOADS_DIR/Server Side Request Forgery" | head -20
```

### Path Traversal

```bash
patt-search "../" "$PAYLOADS_DIR/Directory Traversal" | head -20
patt-search "etc/passwd" "$PAYLOADS_DIR/Directory Traversal" | head -20
```

### IDOR

```bash
patt-search "IDOR" "$PAYLOADS_DIR/Insecure Direct Object References" | head -20
patt-search "object" "$PAYLOADS_DIR/Insecure Direct Object References" | head -20
```

### File Upload

```bash
patt-search "php" "$PAYLOADS_DIR/Upload Insecure Files" | head -20
patt-search "svg" "$PAYLOADS_DIR/Upload Insecure Files" | head -20
```

---

## 7. How to Use It Manually

A good manual workflow:

```text
1. Find an interesting request in Burp.
2. Understand what the endpoint does.
3. Identify the possible vulnerability class.
4. Open the matching PayloadsAllTheThings folder.
5. Pick only 1 to 3 relevant payloads.
6. Test manually in Burp Repeater.
7. Compare the baseline and modified responses.
8. Decide whether the behavior proves impact or not.
```

Example:

```text
Endpoint:
GET /search?q=test

Possible vulnerability:
SQL Injection

Reference folder:
PayloadsAllTheThings/SQL Injection

Manual tests:
- single quote
- boolean condition
- UNION SELECT only if evidence supports it
```

---

## 8. How to Use It with OpenCode

In OpenCode prompts, PayloadsAllTheThings should be used as a reference only.

Example prompt section:

```text
Use my local PayloadsAllTheThings repo as a reference only:
~/Bug_Hunter_Assistant/PayloadsAllTheThings

Use it only to choose 1 to 3 relevant payloads for the selected vulnerability class.
Do not dump huge payload lists.
Do not blindly test every payload.
Explain why each payload is relevant.
```

This keeps the AI focused and avoids noisy testing.

---

## 9. Good Usage Example

Good usage:

```text
The endpoint looks like a search feature.

Use PayloadsAllTheThings SQL Injection methodology to suggest 3 safe manual tests:
1. a syntax-breaking test
2. a boolean-based test
3. a UNION test only if the first tests show evidence
```

Why this is good:

- it is focused
- it uses a small payload set
- it follows a logical order
- it avoids spraying payloads blindly

---

## 10. Bad Usage Example

Bad usage:

```text
Use every SQL injection payload from PayloadsAllTheThings against this target.
```

Why this is bad:

- it is noisy
- it can break rules
- it can cause unnecessary traffic
- it may trigger rate limits or alerts
- it does not teach methodology

---

## 11. Update the Repository

To update PayloadsAllTheThings later:

```bash
cd ~/Bug_Hunter_Assistant/PayloadsAllTheThings
git pull
```

---

## 12. Safety Notes

Payloads are only useful when they are selected based on evidence.

Do not use large payload lists against real targets.

For real bug bounty programs, always respect:

- scope
- rate limits
- program rules
- automation restrictions
- privacy rules
- data handling rules

Recommended safe workflow:

```text
Passive analysis
        ↓
Manual hypothesis
        ↓
Small payload set
        ↓
Burp Repeater
        ↓
Evidence-based validation
```

---

## 13. Summary

PayloadsAllTheThings is a reference library.

Use it to answer:

```text
What should I try for this specific vulnerability class?
```

Do not use it as:

```text
A payload cannon against every parameter.
```

The best value comes from combining it with methodology:

```text
Burp evidence
        ↓
Claude-BugHunter methodology
        ↓
PayloadsAllTheThings reference
        ↓
Manual or controlled testing
```