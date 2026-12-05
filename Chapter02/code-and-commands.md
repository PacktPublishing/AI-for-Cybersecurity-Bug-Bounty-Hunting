# Chapter 2: Building the AI Testing Environment: code and commands

All code, configs and commands from this chapter, grouped by section, in the order they appear in the chapter. Copied from the chapter as written. Run only in your own lab or on systems you are authorised to test.


## Technical requirements


## Choosing an AI agent for MCP automation


## Comparing Claude Desktop's MCP workflow with its usage limits

**Block 1**

```
scan subdomains for target_domain
```

**Block 2**

```
@mcp.tool()
async def scan_subdomains(target: str, domain_file: bool, threads: int = 100):
```

**Block 3**

```
{
  "target": "target_domain",
  "domain_file": false,
  "threads": 100
}
```


## Configuring a local Ollama testing environment


## Selecting Ollama models for open, local cybersecurity work


## Installing Ollama and running models through its command-line interface (CLI)

**Block 4**

```
ollama run llama3
```

**Block 5**

```
hi
```

**Block 6**

```
What can you do for me?
```

**Block 7**

```
/bye
```

**Block 8**

```
ollama run llama3
```


## Adding Open WebUI with Docker

**Block 9**

```
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

**Block 10**

```
http://localhost:3000
```


## Verifying offline chat and local model capabilities


## Configuring Open WebUI for documents, web search, and code execution

**Block 11**

```
Who are you and how can you help me?
```


## Connecting AI agents to MCP reconnaissance


## Comparing MCP deployment paths for Claude Desktop and Open WebUI


## Configuring Claude Desktop with the external attacker MCP server

**Block 12**

```
{
  "mcpServers": {
    "ExternalAttacker-MCP": {
      "command": "python3",
      "args": [
        "/path/to/your/ExternalAttacker-MCP/ExternalAttacker-MCP.py"
      ]
    }
  }
}
```


## Mapping natural-language prompts to reconnaissance tools

**Block 13**

```
do subdomain enumeration on target_domain
```

**Block 14**

```
ALLOWED_TOOLS = [
    "subfinder",
]
```

**Block 15**

```
"""
Scan target domain(s) for subdomains using subfinder binary.

Args:
    target: Domain or file containing domains to scan
    domain_file: Whether target is a file containing domains
    threads: Number of concurrent threads to use
"""

command = [
    "subfinder",
    "-list" if domain_file else "-domain",
    target,
    "-json",
    "-all",
    "-silent",
    "-active",
    "-t",
    str(threads)
]

return run_command(command)
```


## Running reconnaissance through MCP


## Starting the MCP server for subdomain enumeration

**Block 16**

```
python3 ExternalAttacker-MCP.py
```

**Block 17**

```
do subdomain enumeration for target_domain
```

**Block 18**

```
{
  "target": "target_domain",
  "threads": 100,
  "domain_file": false
}
```

**Block 19**

```
Request error: HTTPConnectionPool(host='localhost', ...): Connection refused
```

**Block 20**

```
cyber.target_domain
files.target_domain
english.target_domain
eu.target_domain
cloud.target_domain
```

**Block 21**

```
scan subdomains for target_domain
```

**Block 22**

```
Discovered Subdomains for target_domain:

1. Web Services:
   www.target_domain
   stage.target_domain
   blogs.target_domain
   learn.target_domain
   portal.target_domain

2. Email and Administrative:
   mail.target_domain
   webmail.target_domain
   cpanel.target_domain
   webdisk.target_domain

3. Security Training and CTF Platforms:
   ctf.target_domain
   labs.target_domain
   cybershakti-scoreboard.target_domain
   hacktivate-2k24.target_domain
   cybersage.target_domain
   cybernova.target_domain

4. Miscellaneous:
   claimme.target_domain
   shop.target_domain
```


## Extending Ollama's reconnaissance knowledge and output


## Exploring Ollama's reconnaissance knowledge

**Block 23**

```
do subdomain enumeration for target_domain
```

**Block 24**

```
Do subdomain enumeration for target_domain
```

**Block 25**

```
Give me the complete list of subdomains for target_domain.
```


## Extending reconnaissance results into filtered targets and file-ready output

**Block 26**

```
Do subdomain enumeration for target_domain
```

**Block 27**

```
Okay great, do tech detection of the above found subdomains.
```

**Block 28**

```
list down WordPress detected targets only
```

**Block 29**

```
Can you save the output in PDF format?
```


## Summary
