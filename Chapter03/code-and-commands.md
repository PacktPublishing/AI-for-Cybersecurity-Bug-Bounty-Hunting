# Chapter 3: Reconnaissance and Asset Prioritization: commands

All commands from this chapter, grouped by section, in the order they appear in the chapter. Copied from the chapter as written. Run them only in your own lab or on systems you are authorised to test.


## Establishing target scope and a manual-to-AI reconnaissance workflow

**Command 1**

```bash
curl -X POST http://127.0.0.1:8000/run \
-H "Content-Type: application/json" \
-d '{"task":"subdomain_enum", "domain":"TARGET_DOMAIN.com"}'
```


## Running passive enumeration with Subfinder and its data sources

**Command 2**

```bash
subfinder -h
```

**Command 3**

```bash
subfinder -d TARGET_DOMAIN.com | tee TARGET_DOMAIN-passive.txt
```

**Command 4**

```bash
subfinder -d TARGET_DOMAIN.com -v | tee TARGET_DOMAIN-passive.txt
```


## Discovering subdomains with customized DNS wordlists

**Command 5**

```bash
cat best-dns-wordlist.txt|wc -l
```


## Validating hidden assets against passive enumeration results

**Command 6**

```bash
./subbrute.sh TARGET_DOMAIN.com
```


## Installing HTTPX and its headless Chromium dependencies

**Command 7**

```bash
httpx
```

**Command 8**

```bash
httpx
```


## Capturing screenshots from enumerated subdomains

**Command 9**

```bash
subfinder -d TARGET_DOMAIN.com -silent | httpx -ss -json -o ./output_TARGET_DOMAIN.jsonl
```

**Command 10**

```bash
subfinder -d TARGET_DOMAIN.com -silent | httpx -screenshot -srd output
```


## Tuning screenshot timing and MCP-based visual automation

**Command 11**

```bash
ollama run llama3
```

**Command 12**

```bash
ollama help
```
