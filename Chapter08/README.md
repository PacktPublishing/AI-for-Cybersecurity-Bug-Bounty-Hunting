# Chapter 8: Understanding WAF Rules and Evaluating Bypass Techniques

Resources for this chapter of the book. Everything here is copied from the chapter itself; nothing is added.

## Tools and versions (from the chapter)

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

## Files

### [code-and-commands.md](code-and-commands.md)

Code, commands and configs from the chapter, in chapter order, grouped by section.

Sections:

- Examining OWASP Core Rule Set files for XSS detection
- Testing ModSecurity protections in a live Apache application
- Identifying deployed WAFs with WAFW00F
- Inspecting blocked XSS and SQL injection requests through firewall logs
- Using an Ollama knowledge base for WAF analysis
- Automating WAF testing through an MCP server

### [configs.md](configs.md)

Model settings and configs used in the chapter.

### [prompts.md](prompts.md)

All prompts from the chapter, each under its own heading.

Contains 6 prompt(s).

## Notes

- Use TARGET_DOMAIN / YOUR_TARGET as placeholders and test only targets you are authorised to test.
- Book GitHub repository: https://github.com/hacktifytechnologies/AI-for-Security-Resources
