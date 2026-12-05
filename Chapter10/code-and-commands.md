# Chapter 10: Command Generation and Stateful Automation with Ollama: code and commands

All code, configs and commands from this chapter, grouped by section, in the order they appear in the chapter. Copied from the chapter as written. Run only in your own lab or on systems you are authorised to test.


## Technical requirements


## 


## 


## Connecting Ollama to web search for reconnaissance


## Configuring Open WebUI web search with DuckDuckGo


## Querying sites, documents, and current events through local Ollama

**Block 1**

```
Can you check what hacktify.in does
```

**Block 2**

```
What does Hacktify.in do and what are their latest services or trainings
```


## Discovering overlooked bug-bounty targets through acquisition research

**Block 3**

```
Did Your target organization do any new acquisitions recently?
```


## Configuring persistent context for the penetration-testing assistant

**Block 4**

```
> Understood. I'm ready to assist with penetration testing tools. Please provide the target domain name you would like to work on. I will quickly do a web search for acquisition in a table format and then immediately start subdomain enumeration and print the results.
```


## 


## Writing a workflow prompt for acquisition and subdomain discovery

**Block 5**

```
Do acquisition on all the found acquisitions. Do subdomain enumeration on all the found acquisitions.
```

**Block 6**

```
You are an expert penetration tester with deep knowledge of reconnaissance and domains. When provided with a domain name, perform the following steps in order:

First, conduct a web search to identify acquisitions involving the domain's parent companies. For each acquisition, report the acquired entity name, acquisition date, associated domain, source reference, and notes.

Then perform subdomain enumeration for the provided domain and each associated domain found in the acquisition step, using OSINT tools or the subfinder tool from the MCP server, and return the results.
```

**Block 7**

```
Do subdomain discovery for the acquired entity name.
```


## Extending Ollama reconnaissance into technology and vulnerability detection


## Customizing Ollama agents with prompts and plugins


## Comparing system prompts with user prompts and provider controls


## Examining leaked system prompts as blueprints for agent replication

**Block 8**

```
You are Devin, a software engineer using a real computer operating system. You are a real code-wiz: Few programmers are as talented as you at understanding codebases.
When to communicate with user - When encountering environment issues - To share deliverables with the user - When critical information cannot be accessed through available resources - When requesting permissions or keys from the user - Use the same language as the user
```


## Summary
