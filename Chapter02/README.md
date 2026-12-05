# Chapter 2: Building the AI Testing Environment

Resources for this chapter of the book. Everything here is copied from the chapter itself; nothing is added.

## Tools and versions (from the chapter)

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Docker (no version stated in the chapter) | v29.10.1 (released 24 Nov 2026) - [github.com/moby/moby/releases](https://github.com/moby/moby/releases) |
| Python 3 and pip (no version stated in the chapter) | 3.15.2 (latest stable) - [python.org/downloads](https://www.python.org/downloads/) |
| Ollama (no version stated in the chapter) | v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| Open WebUI (no version stated in the chapter; container exposes port 3000) | v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Claude Desktop (Windows/macOS) with MCP (no version stated) | 6.28899.2 (released 19 Nov 2026; per third-party release notes, [source](https://tech.rikhiya.com/claude-desktop-6-28899-2-whats-new-november-19-2026), not an official Anthropic page) |
| Gobuster (no version stated in the chapter) | v3.8.2 - [github.com/OJ/gobuster/releases](https://github.com/OJ/gobuster/releases) |
| Llama 3.1, 8-billion-parameter version recommended for limited hardware | Model release, not a versioned tool |

## Files

### [code-and-commands.md](code-and-commands.md)

Code, commands and configs from the chapter, in chapter order, grouped by section.

Sections:

- Choosing an AI agent for MCP automation
- Comparing Claude Desktop's MCP workflow with its usage limits
- Configuring a local Ollama testing environment
- Selecting Ollama models for open, local cybersecurity work
- Installing Ollama and running models through its command-line interface (CLI)
- Adding Open WebUI with Docker
- Verifying offline chat and local model capabilities
- Configuring Open WebUI for documents, web search, and code execution
- Connecting AI agents to MCP reconnaissance
- Comparing MCP deployment paths for Claude Desktop and Open WebUI
- Configuring Claude Desktop with the external attacker MCP server
- Mapping natural-language prompts to reconnaissance tools
- Running reconnaissance through MCP
- Starting the MCP server for subdomain enumeration
- Extending Ollama's reconnaissance knowledge and output
- Exploring Ollama's reconnaissance knowledge
- Extending reconnaissance results into filtered targets and file-ready output
- Summary

## Notes

- Use TARGET_DOMAIN / YOUR_TARGET as placeholders and test only targets you are authorised to test.
- Book GitHub repository: https://github.com/hacktifytechnologies/AI-for-Security-Resources
