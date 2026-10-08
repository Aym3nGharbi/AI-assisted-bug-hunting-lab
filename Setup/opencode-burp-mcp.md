# OpenCode + Burp MCP Setup

This file explains how to connect OpenCode with Burp Suite using PortSwigger's Burp MCP Server.

The goal is to allow OpenCode to inspect Burp HTTP history and, when explicitly allowed, perform controlled request testing through Burp MCP.

---

## 1. Create the Workspace

Create a dedicated workspace:

```bash
mkdir -p ~/Bug_Hunter_Assistant
cd ~/Bug_Hunter_Assistant
```

Expected structure later:

```text
Bug_Hunter_Assistant/
├── Claude-BugHunter/
├── mcp-server/
└── PayloadsAllTheThings/
```

---

## 2. Install OpenCode

Install OpenCode:

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

Verify installation:

```bash
opencode --version
```

Start OpenCode:

```bash
opencode
```

Exit OpenCode if needed, then continue the setup.

---

## 3. Install Claude-BugHunter

Clone the repository:

```bash
cd ~/Bug_Hunter_Assistant
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```

Enter the directory:

```bash
cd Claude-BugHunter
```

Run the installer:

```bash
bash scripts/install.sh
```

Return to the main workspace:

```bash
cd ..
```

Claude-BugHunter provides methodology and skills for:

- HTTP analysis
- endpoint analysis
- request analysis
- vulnerability analysis
- bug bounty workflows
- triage and reporting logic

---

## 4. Install Burp MCP Server

Clone PortSwigger's MCP server:

```bash
cd ~/Bug_Hunter_Assistant
git clone https://github.com/PortSwigger/mcp-server.git
```

Enter the project:

```bash
cd mcp-server
```

---

## 5. Install Java 21

The MCP server build requires Java 21.

Install OpenJDK 21:

```bash
sudo apt update
sudo apt install openjdk-21-jdk
```

Verify:

```bash
java -version
javac -version
```

Expected result:

```text
java 21.x
javac 21.x
```

---

## 6. Select Java 21

If multiple Java versions are installed, select Java 21 manually:

```bash
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

Choose the Java 21 option for both.

Verify again:

```bash
java -version
javac -version
```

---

## 7. Configure JAVA_HOME

Set `JAVA_HOME` for the current terminal session:

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
echo $JAVA_HOME
```

Expected output:

```text
/usr/lib/jvm/java-21-openjdk-amd64
```

Make it persistent in Zsh:

```bash
grep -qxF 'export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64' ~/.zshrc || echo 'export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64' >> ~/.zshrc

grep -qxF 'export PATH=$JAVA_HOME/bin:$PATH' ~/.zshrc || echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.zshrc

source ~/.zshrc
```

Verify everything:

```bash
java -version
javac -version
echo $JAVA_HOME
```

---

## 8. Verify Gradle

From inside the `mcp-server` directory:

```bash
cd ~/Bug_Hunter_Assistant/mcp-server
./gradlew --version
```

Make sure Gradle is using Java 21.

---

## 9. Build the MCP Server

Build the project:

```bash
./gradlew build
```

A successful build should end with:

```text
BUILD SUCCESSFUL
```

Verify the important files:

```bash
ls -lh build/libs/burp-mcp-all.jar
ls -lh libs/mcp-proxy-all.jar
```

Expected files:

```text
build/libs/burp-mcp-all.jar
libs/mcp-proxy-all.jar
```

---

## 10. Understand the Two JAR Files

There are two important JAR files.

### Burp Extension

```text
build/libs/burp-mcp-all.jar
```

This file is loaded into Burp Suite as a Java extension.

### MCP Proxy

```text
libs/mcp-proxy-all.jar
```

This file is used by OpenCode.

Do not load `mcp-proxy-all.jar` into Burp.

---

## 11. Load the Burp Extension

Open Burp Suite.

Go to:

```text
Extensions
→ Installed
→ Add
```

Use:

```text
Extension type: Java
```

Select:

```text
~/Bug_Hunter_Assistant/mcp-server/build/libs/burp-mcp-all.jar
```

After loading the extension, Burp should start the MCP server on:

```text
127.0.0.1:9876
```

---

## 12. Test the Burp MCP Server

Run:

```bash
curl -i http://127.0.0.1:9876/
```

Expected response:

```text
HTTP/1.1 200 OK
Content-Type: text/event-stream

event: endpoint
data: ?sessionId=...
```

If you see this, the Burp MCP server is working.

---

## 13. Configure OpenCode

Create the OpenCode config directory:

```bash
mkdir -p ~/.config/opencode
```

Create or edit the config file:

```bash
nano ~/.config/opencode/opencode.json
```

Paste this configuration:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "burp": {
        "type": "local",
        "command": [
          "/usr/bin/java",
          "-jar",
          "/home/aymen/Bug_Hunter_Assistant/mcp-server/libs/mcp-proxy-all.jar",
          "--sse-url",
          "http://127.0.0.1:9876"
        ]
      }
    }
  }
}
```

Important: change this path if your username or workspace path is different:

```text
/home/aymen/Bug_Hunter_Assistant/mcp-server/libs/mcp-proxy-all.jar
```

Save the file:

```text
CTRL + O
Enter
CTRL + X
```

---

## 14. Verify OpenCode MCP Connection

Start OpenCode:

```bash
opencode
```

Inside OpenCode, run:

```text
/mcp
```

You should see:

```text
burp
```

If `burp` appears, OpenCode is connected to Burp through MCP.

---

## 15. Final Architecture

```text
OpenCode
   │
   │ starts local MCP proxy
   ▼
mcp-proxy-all.jar
   │
   │ connects to SSE
   ▼
Burp MCP Server :9876
   │
   ▼
Burp Suite
   │
   ▼
HTTP History
```

---

## 16. Basic Test Prompt

Once the connection works, you can test it with a passive prompt:

```text
Use the burp MCP server to inspect Burp HTTP History.

Mode:
PASSIVE ANALYSIS ONLY.

Rules:
- Do not send requests.
- Do not replay requests.
- Do not fuzz.
- Do not scan.
- Only inspect existing Burp requests and responses.

Return:
1. Hosts seen
2. Interesting endpoints
3. Parameters
4. Authentication/session observations
5. Possible vulnerability classes
6. Suggested manual tests
```

---

## Troubleshooting

### Problem: Burp MCP endpoint does not respond

Check:

```bash
curl -i http://127.0.0.1:9876/
```

If it fails:

- Make sure Burp Suite is running
- Make sure the Burp MCP extension is loaded
- Make sure you loaded `burp-mcp-all.jar`, not `mcp-proxy-all.jar`

---

### Problem: OpenCode does not show `burp`

Check the config file:

```bash
cat ~/.config/opencode/opencode.json
```

Make sure the path to `mcp-proxy-all.jar` is correct.

Also make sure Burp MCP is running:

```bash
curl -i http://127.0.0.1:9876/
```

---

### Problem: Java version mismatch

Verify:

```bash
java -version
javac -version
echo $JAVA_HOME
```

Expected:

```text
java 21.x
javac 21.x
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
```

---

## Safety Note

This setup can support both passive and active testing.

Use passive analysis for real targets unless you are fully authorized and understand the risk.

Use controlled active testing only in local labs or explicitly authorized environments.