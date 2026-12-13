# Tools and Versions

Tools and versions used in each chapter, taken from each chapter's Technical requirements. Book resources: https://github.com/hacktifytechnologies/AI-for-Security-Resources

Where a chapter states no version, it is marked as such; none were added.

The "Current version" column was added on 2026-12-05 by checking each tool's official source (GitHub releases, official site). Book versions are kept unchanged in the first column. Entries that could not be verified are marked "not verified".

## Chapter 1: Bug Bounty Strategy and Program Selection

- No tools or versions are stated in the chapter.

## Chapter 2: Building the AI Testing Environment

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Docker (no version stated in the chapter) | v29.10.1 (released 24 Nov 2026) - [github.com/moby/moby/releases](https://github.com/moby/moby/releases) |
| Python 3 and pip (no version stated in the chapter) | 3.15.2 (latest stable) - [python.org/downloads](https://www.python.org/downloads/) |
| Ollama (no version stated in the chapter) | v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| Open WebUI (no version stated in the chapter; container exposes port 3000) | v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Claude Desktop (Windows/macOS) with MCP (no version stated) | 6.28899.2 (released 19 Nov 2026; per third-party release notes, [source](https://tech.rikhiya.com/claude-desktop-6-28899-2-whats-new-november-19-2026), not an official Anthropic page) |
| Gobuster (no version stated in the chapter) | v3.8.2 - [github.com/OJ/gobuster/releases](https://github.com/OJ/gobuster/releases) |
| Llama 3.1, 8-billion-parameter version recommended for limited hardware | Model release, not a versioned tool |

## Chapter 3: Reconnaissance and Asset Prioritization

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Ollama 0.40.21 | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| Open WebUI 0.13.5 | Same as book - v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Subfinder 2.17.0 | Same as book - v2.17.0 - [github.com/projectdiscovery/subfinder/releases](https://github.com/projectdiscovery/subfinder/releases) |
| HTTPX 1.13.0 (example starts from v1.6.9, then updates to latest) | Same as book - v1.13.0 (released 2 Dec 2026) - [github.com/projectdiscovery/httpx/releases](https://github.com/projectdiscovery/httpx/releases) |
| curl 8.23.0 | Same as book - 8.23.0 - [github.com/curl/curl/releases](https://github.com/curl/curl/releases) |
| A web browser (to open the HTTPX HTML screenshot index) | Not a versioned tool |

## Chapter 4: Connecting AI to Reconnaissance Tools with MCP

| Tool / item (as listed in the book) | Current version (checked 2026-12-13) |
| --- | --- |
| Python 3.12 | 3.15.2 (latest stable) - [python.org/downloads](https://www.python.org/downloads/) |
| Flask 3.1.3 | Same as book - 3.1.3 - [github.com/pallets/flask/releases](https://github.com/pallets/flask/releases) |
| flask_cors 6.0.5 | Same as book - 6.0.5 - [pypi.org/project/Flask-Cors](https://pypi.org/project/Flask-Cors/) |
| curl 8.24.0 | Same as book - 8.24.0 - [curl.se/download.html](https://curl.se/download.html) |
| ngrok 3.8.0 | Current release v3.39.14 (released 11 Dec 2026) - [ngrok.com/docs/agent/changelog](https://ngrok.com/docs/agent/changelog) |
| Ollama 0.40.22 | Same as book - v0.40.22 - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| Open Web UI 0.14.0 | Same as book - v0.14.0 - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Subfinder 2.16.0 | Same as book - v2.16.0 (released 22 Aug 2026) - [github.com/projectdiscovery/subfinder/releases](https://github.com/projectdiscovery/subfinder/releases) |
| HTTPX 1.13.1 | Same as book - v1.13.1 (released 7 Dec 2026) - [github.com/projectdiscovery/httpx/releases](https://github.com/projectdiscovery/httpx/releases) |

## Chapter 5: Using RAG and External Knowledge for Security Testing

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Docker 29.10.1 or later | Same as book - v29.10.1 (released 24 Nov 2026) - [github.com/moby/moby/releases](https://github.com/moby/moby/releases) |
| Llama 3.1 (8B instruct) | Model release, not a versioned tool |
| Ollama 0.40.21 or later | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |

## Chapter 6: JavaScript Analysis and Vulnerability Validation

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| GPT4All 3.10 or later | Same as book - v3.10.0 - [github.com/nomic-ai/gpt4all/releases](https://github.com/nomic-ai/gpt4all/releases) |
| Flask 3.1 or later | Same as book - 3.1.3 - [github.com/pallets/flask/releases](https://github.com/pallets/flask/releases) |
| Docker 29.0 or later | v29.10.1 (book says 29.0 or later, so covered) - [github.com/moby/moby/releases](https://github.com/moby/moby/releases) |
| Open WebUI 0.13.5 or later | Same as book - v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Ollama 0.40.21 or later | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |

## Chapter 7: AI-Assisted API Testing with Postman

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| curl 8.23.0 | Same as book - 8.23.0 - [github.com/curl/curl/releases](https://github.com/curl/curl/releases) |
| Docker Engine 29.10.1 | Same as book - v29.10.1 (released 24 Nov 2026) - [github.com/moby/moby/releases](https://github.com/moby/moby/releases) |
| Git 2.56.1 | Same as book - 2.56.1 - [git-scm.com](https://git-scm.com/) |
| Docker Compose v5.8.1 | Same as book - v5.8.1 (released 27 Nov 2026) - [github.com/docker/compose/releases](https://github.com/docker/compose/releases) |
| wget 1.25.0 | Same as book - 1.25.0 - [gitlab.com/gnuwget/wget tags](https://gitlab.com/gnuwget/wget/-/tags) |
| Burp Suite Community Edition 2026.11.3 | Same as book - 2026.11.3 (released 25 Nov 2026) - [portswigger.net/burp/releases](https://portswigger.net/burp/releases) |
| Postman 12.39.6 (free account, also required for Postbot) and Postbot | Same as book - 12.39.6 - [dl.pstmn.io/api/version/latest](https://dl.pstmn.io/api/version/latest). Postbot is a Postman feature, no separate version. |
| GPT4All 3.10.0 with Meta-Llama-3.1-8B-Instruct-Q4_0 | Same as book - v3.10.0 - [github.com/nomic-ai/gpt4all/releases](https://github.com/nomic-ai/gpt4all/releases). The model file is a model release, not versioned. |
| Ollama v0.40.21 | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| An MCP server setup | Not a versioned tool |
| A Cloudflare account | Not a versioned tool |

## Chapter 8: Understanding WAF Rules and Evaluating Bypass Techniques

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Python with Requests 2.34.2 | Same as book - 2.34.2 - [github.com/psf/requests/releases](https://github.com/psf/requests/releases) |
| Apache HTTP Server 2.4.71 | Same as book - 2.4.71 - [httpd.apache.org/download.cgi](https://httpd.apache.org/download.cgi) |
| ModSecurity (with Apache HTTP Server) | Same as book - v2.9.15 (2.x line, used with Apache); the separate v3 line is at v3.0.17 - [github.com/owasp-modsecurity/ModSecurity/releases](https://github.com/owasp-modsecurity/ModSecurity/releases) |
| OWASP Core Rule Set 4.30.0 | DIFFERS: book 4.30.0, current v4.31.0 (released 23 Nov 2026) - [github.com/coreruleset/coreruleset/releases](https://github.com/coreruleset/coreruleset/releases) |
| Kali Linux (for WAFW00F) | 2026.3 - [kali.org/get-kali](https://www.kali.org/get-kali/) |
| WAFW00F 2.4.2 installed separately | Same as book - v2.4.2 - [github.com/EnableSecurity/wafw00f/releases](https://github.com/EnableSecurity/wafw00f/releases) |
| Docker Engine 29.10.1 | Same as book - v29.10.1 (released 24 Nov 2026) - [github.com/moby/moby/releases](https://github.com/moby/moby/releases) |
| Open WebUI v0.13.5 | Same as book - v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Ollama v0.40.21 with a Mixtral or Llama model | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases). Mixtral/Llama are model releases, not versioned. |
| An MCP server setup | Not a versioned tool |

## Chapter 9: Shell Globbing and Command Interpretation

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Linux system with root access | Not a versioned tool |
| Ollama v0.40.21 | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| ModSecurity v2.9.15 for Apache HTTP Server 2.4.71 | ModSecurity same as book - v2.9.15 (2.x line, used with Apache); the separate v3 line is at v3.0.17 - [github.com/owasp-modsecurity/ModSecurity/releases](https://github.com/owasp-modsecurity/ModSecurity/releases). Apache same as book - 2.4.71 - [httpd.apache.org/download.cgi](https://httpd.apache.org/download.cgi) |
| OWASP Core Rule Set 4.30.0 (same as Chapter 8) | DIFFERS: book 4.30.0, current v4.31.0 (released 23 Nov 2026) - [github.com/coreruleset/coreruleset/releases](https://github.com/coreruleset/coreruleset/releases) |

## Chapter 10: Command Generation and Stateful Automation with Ollama

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Ollama v0.40.21 | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| Open WebUI v0.13.5 | Same as book - v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Docker Engine v29.10.1 | Same as book - v29.10.1 (released 24 Nov 2026) - [github.com/moby/moby/releases](https://github.com/moby/moby/releases) |
| Subfinder v2.17.0 | Same as book - v2.17.0 - [github.com/projectdiscovery/subfinder/releases](https://github.com/projectdiscovery/subfinder/releases) |
| MCP specification revision 2026-07-28 | Same as book - 2026-07-28 is the latest revision - [modelcontextprotocol.io/specification/latest](https://modelcontextprotocol.io/specification/latest) |

## Chapter 11: Creating and Validating Nuclei Templates with AI

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Nuclei v3.11.1 or later | Same as book - v3.11.1 - [github.com/projectdiscovery/nuclei/releases](https://github.com/projectdiscovery/nuclei/releases) |
| Burp Suite 2026.11.2 or later | 2026.11.3 (book says 2026.11.2 or later, so covered) - [portswigger.net/burp/releases](https://portswigger.net/burp/releases) |
| curl 8.23.0 or later | Same as book - 8.23.0 - [github.com/curl/curl/releases](https://github.com/curl/curl/releases) |
| Ollama v0.40.17 or later | v0.40.21 (book says 0.40.17 or later, so covered) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| Open WebUI v0.13.5 | Same as book - v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| A model workspace with a Knowledge feature | Not a versioned tool |

## Chapter 12: Writing Evidence-Based VAPT and Bug Bounty Reports

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Open WebUI v0.8.5 (local) | DIFFERS: book v0.8.5, current v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Llama 3.1 8B | Model release, not a versioned tool |
| sqlmap 1.10.12 | DIFFERS: 1.10.11 (latest tag, 30 Oct 2026); the book's 1.10.12 does not exist as a tag - [github.com/sqlmapproject/sqlmap/tags](https://github.com/sqlmapproject/sqlmap/tags) |
| Web search enabled in the LLM environment | Not a versioned tool |

