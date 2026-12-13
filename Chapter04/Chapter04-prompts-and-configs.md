# Prompts

## Prompt 1: Executing subdomain enumeration through the MCP server

```text
use tool, do subdomain enumeration for TARGET_DOMAIN and print all the subdomains.
```

## Prompt 2: Generating an HTTPX technology-detection tool with Ollama

```text
hi Read the below
Python Flask Application

And hence the
To do Tech detection Using HTTPX tools
```

## Prompt 3: Troubleshooting multi-tool reconnaissance requests and server errors

```text
use tool
Do subdomain enumeration on hacktify.in and then perform technology detection on them using HTTPX.
```

# Configs

## Config 1: Defining the OpenAPI specification and launching the Flask server

```json
{
  "openapi": "3.0.0",
  "info": {
    "title": "MCP Recon API",
    "version": "1.0.0"
  },
  "paths": {
    "/run-subfinder": {
      "post": {
        "operationId": "runsubfinder",
        "summary": "runsubfinder",
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "domain": {
                    "type": "string"
                  }
                },
                "required": [
                  "domain"
                ]
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Subdomains discovered successfully"
          }
        }
      }
    }
  }
}
```

## Config 2: Generating an HTTPX technology-detection tool with Ollama

```json
"post": {
  "operationId": "runHttpxTechDetection",
  "summary": "Run HTTPX Tech Detection",
  "requestBody": {
    "required": true,
    "content": {
      "application/json": {
        "schema": {
          "type": "object",
          "properties": {
            "domain": {
              "type": "string"
            }
          },
          "required": [
            "domain"
          ]
        }
      }
    }
  },
  "responses": {
    "200": {
      "description": "Tech detection results"
    }
  }
}
```
