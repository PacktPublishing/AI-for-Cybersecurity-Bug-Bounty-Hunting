# Chapter 3: Reconnaissance and Asset Prioritization

Resources for this chapter of the book. Everything here is copied from the chapter itself; nothing is added.

## Tools and versions (from the chapter)

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Ollama 0.40.21 | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| Open WebUI 0.13.5 | Same as book - v0.13.5 (released 25 Nov 2026) - [github.com/open-webui/open-webui/releases](https://github.com/open-webui/open-webui/releases) |
| Subfinder 2.17.0 | Same as book - v2.17.0 - [github.com/projectdiscovery/subfinder/releases](https://github.com/projectdiscovery/subfinder/releases) |
| HTTPX 1.13.0 (example starts from v1.6.9, then updates to latest) | Same as book - v1.13.0 (released 2 Dec 2026) - [github.com/projectdiscovery/httpx/releases](https://github.com/projectdiscovery/httpx/releases) |
| curl 8.23.0 | Same as book - 8.23.0 - [github.com/curl/curl/releases](https://github.com/curl/curl/releases) |
| A web browser (to open the HTTPX HTML screenshot index) | Not a versioned tool |

## Files

### [code-and-commands.md](code-and-commands.md)

Code, commands and configs from the chapter, in chapter order, grouped by section.

Sections:

- Establishing target scope and a manual-to-AI reconnaissance workflow
- Running passive enumeration with Subfinder and its data sources
- Discovering subdomains with customized DNS wordlists
- Validating hidden assets against passive enumeration results
- Installing HTTPX and its headless Chromium dependencies
- Capturing screenshots from enumerated subdomains
- Tuning screenshot timing and MCP-based visual automation

### [prompts-and-configs.md](prompts-and-configs.md)

All prompts, configs and templates from the chapter, each under its own heading.

Contains 4 prompt(s) and 1 config/template file(s).

## Notes

- Use TARGET_DOMAIN / YOUR_TARGET as placeholders and test only targets you are authorised to test.
- Book GitHub repository: https://github.com/hacktifytechnologies/AI-for-Security-Resources
