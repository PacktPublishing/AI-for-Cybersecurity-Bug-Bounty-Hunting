# Chapter 9: Shell Globbing and Command Interpretation

Resources for this chapter of the book. Everything here is copied from the chapter itself; nothing is added.

## Tools and versions (from the chapter)

| Tool / item (as listed in the book) | Current version (checked 2026-12-05) |
| --- | --- |
| Linux system with root access | Not a versioned tool |
| Ollama v0.40.21 | Same as book - v0.40.21 (released 4 Dec 2026) - [github.com/ollama/ollama/releases](https://github.com/ollama/ollama/releases) |
| ModSecurity v2.9.15 for Apache HTTP Server 2.4.71 | ModSecurity same as book - v2.9.15 (2.x line, used with Apache); the separate v3 line is at v3.0.17 - [github.com/owasp-modsecurity/ModSecurity/releases](https://github.com/owasp-modsecurity/ModSecurity/releases). Apache same as book - 2.4.71 - [httpd.apache.org/download.cgi](https://httpd.apache.org/download.cgi) |
| OWASP Core Rule Set 4.30.0 (same as Chapter 8) | DIFFERS: book 4.30.0, current v4.31.0 (released 23 Nov 2026) - [github.com/coreruleset/coreruleset/releases](https://github.com/coreruleset/coreruleset/releases) |

## Files

### [code-and-commands.md](code-and-commands.md)

Code, commands and configs from the chapter, in chapter order, grouped by section.

Sections:

- Establishing shell globbing foundations
- Examining Linux command execution and file access
- Testing direct file-read commands against WAFs
- Applying shell globbing to bypass web application firewalls

## Notes

- Use TARGET_DOMAIN / YOUR_TARGET as placeholders and test only targets you are authorised to test.
- Book GitHub repository: https://github.com/hacktifytechnologies/AI-for-Security-Resources
