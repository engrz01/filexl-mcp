# FileXL MCP Server

[![FileXL – Large File Transfer MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.filexl/filexl/badges/score.svg)](https://glama.ai/mcp/connectors/com.filexl/filexl)

<!-- mcp-name: com.filexl/filexl -->

**Let AI agents send large files, get share links and read files people sent to your Dropzone.**

FileXL MCP is a hosted, remote [Model Context Protocol](https://modelcontextprotocol.io) server for [FileXL](https://www.filexl.com), the large file transfer service. Connect it to Claude Code, Cursor, Windsurf, VS Code, Gemini CLI or any MCP client, then ask in plain words:

> "Send `build/app-release.apk` with FileXL and give me the link."

The agent uploads the file to your FileXL account and replies with a share link and a 6-character code that anyone can open in a browser, with no account and no AI tool on their side.

- **Endpoint:** `https://www.filexl.com/mcp.php`
- **Transport:** Streamable HTTP (JSON-RPC 2.0)
- **Auth:** `Authorization: Bearer fxk_...` (free API key)
- **MCP Registry:** [`com.filexl/filexl`](https://registry.modelcontextprotocol.io/v0/servers?search=com.filexl)
- **Guide:** https://www.filexl.com/ai-agents-file-transfer/

Nothing to install or host: the server runs on FileXL.

---

## Quick start

### 1. Get a free API key

Sign in at [filexl.com](https://www.filexl.com) and open **[API keys](https://www.filexl.com/api-keys.php)**. Create a key and copy it (it is shown only once).

### 2. Add FileXL to your AI tool

Replace `fxk_YOUR_KEY` with your key.

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http filexl https://www.filexl.com/mcp.php --header "Authorization: Bearer fxk_YOUR_KEY"
```
</details>

<details>
<summary><b>Cursor / Windsurf</b> (<code>mcp.json</code>)</summary>

```json
{
  "mcpServers": {
    "filexl": {
      "url": "https://www.filexl.com/mcp.php",
      "headers": { "Authorization": "Bearer fxk_YOUR_KEY" }
    }
  }
}
```
</details>

<details>
<summary><b>VS Code</b> (<code>.vscode/mcp.json</code>)</summary>

```json
{
  "servers": {
    "filexl": {
      "type": "http",
      "url": "https://www.filexl.com/mcp.php",
      "headers": { "Authorization": "Bearer fxk_YOUR_KEY" }
    }
  }
}
```
</details>

<details>
<summary><b>Gemini CLI</b> (<code>settings.json</code>)</summary>

```json
{
  "mcpServers": {
    "filexl": {
      "httpUrl": "https://www.filexl.com/mcp.php",
      "headers": { "Authorization": "Bearer fxk_YOUR_KEY" }
    }
  }
}
```
</details>

<details>
<summary><b>Any other MCP client</b></summary>

```
Server URL:  https://www.filexl.com/mcp.php
Transport:   Streamable HTTP
Header:      Authorization: Bearer fxk_YOUR_KEY
```
</details>

### 3. Ask your agent

```
Send report.pdf with FileXL and give me the link.
```

---

## Tools

| Tool | What it does |
|---|---|
| `upload_file` | Upload a file the agent already has (up to 15 MB, base64 or text). Returns a link and a 6-character code. |
| `upload_from_url` | FileXL downloads a public http(s) file (up to 500 MB, or the plan limit if lower) and returns a FileXL link. |
| `create_upload_command` | For agents that can run shell commands: returns a Python 3 command that uploads a local file of any size the plan allows, in resumable 10 MB pieces. |
| `list_my_files` | Recent uploads with links, size, downloads and expiry. |
| `get_file` | Details of one file by its code or link. |
| `delete_file` | Moves a file to the bin so its link stops working. Agents should ask the user first. |
| `get_my_dropzone` | The user's Dropzone link (`filexl.com/username`), where anyone can send them files without an account, plus its status and limits. |
| `list_dropzone_files` | Files people sent to the user's Dropzone, with sender name or ID when given. |
| `get_account` | Plan, largest file allowed and how long files are kept. |
| `filexl_info` | What FileXL is and how to get a key. Works without a key. |

Every tool has an input schema; tools that return data also declare an output schema (`structuredContent`).

---

## Example prompts

- "Upload `https://example.com/brochure.pdf` to FileXL and write a short WhatsApp message with the link."
- "Zip the `dist` folder, send it with FileXL and paste the link into the release notes."
- "Which files did students send to my Dropzone since Monday? List names and roll numbers."
- "What is my FileXL Dropzone link? Add it to my email signature."
- "Delete the FileXL file with code `3f9a1c`."

---

## Two-way file delivery

**Agent → person.** Agents create builds, reports, exports and media inside a sandbox or on one computer. FileXL turns them into a link that anyone can open in a browser.

**People → agent.** Share your Dropzone link. Clients or students send files without signing up, and your agent can list what arrived, who sent it and when.

---

## Limits and safety

- Your normal FileXL plan applies (file size, retention). Uploads go through the same checks as the website, including blocked file types.
- Each key: 60 requests per minute and 2,000 per day. Up to 5 keys per account.
- Only a SHA-256 hash of each key is stored. Delete a key at any time on the [API keys](https://www.filexl.com/api-keys.php) page.
- `upload_from_url` only fetches public http/https addresses on ports 80 and 443 and refuses private or local IP ranges.
- An agent only sees the user's own files and Dropzone files.
- Files sent by agents are marked as "AI Agent" in the account.

Not yet available: sign-in (OAuth) for the ChatGPT and Claude.ai connector directories.

---

## Try it with curl

```bash
curl -s -X POST https://www.filexl.com/mcp.php \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer fxk_YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"upload_file","arguments":{"filename":"hello.txt","text":"Hello from my agent"}}}'
```

Windows (cmd):

```
curl.exe -s -X POST https://www.filexl.com/mcp.php -H "Content-Type: application/json" -H "Authorization: Bearer fxk_YOUR_KEY" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"tools/call\",\"params\":{\"name\":\"upload_file\",\"arguments\":{\"filename\":\"hello.txt\",\"text\":\"Hello\"}}}"
```

---

## Links

- FileXL: https://www.filexl.com
- Guide for AI agents: https://www.filexl.com/ai-agents-file-transfer/
- API keys: https://www.filexl.com/api-keys.php
- Server card: https://www.filexl.com/.well-known/mcp/server-card.json
- llms.txt: https://www.filexl.com/llms.txt
- Support: support@filexl.com

This repository holds the documentation and registry metadata for the hosted FileXL MCP server. The server itself runs at `https://www.filexl.com/mcp.php`.
