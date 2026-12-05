# Prompts

## Prompt 1: establishing target scope and a manual

```text
*.TARGET_DOMAIN.com/
```

## Prompt 2: discovering subdomains with customized dns wordlists

```text
domain=$1
while read sub;do
        if host $sub.$domain &> /dev/null; then
                echo "$sub.$domain";
        fi
done < best-dns-wordlist.txt
```

## Prompt 3: using acquisition data to identify new

```text
> Hey, List all of them in table format and sort them based on recent acquisitions.
```

## Prompt 4: configuring ollama system prompts for repeatable

```text
Behave like a penetration tester expert. Whenever I give a name or domain name of any target, quickly do a web search and find all acquisitions for it in a table format, in latest-to-old or recent-top-to-bottom order. Next, immediately start subdomain enumeration and tech detection.
```

# Configs

## Config 1: establishing target scope and a manual

```json
{
  "targets": {
    "in_scope": [
      {
        "type": "website",
        "target": "https://TARGET_DOMAIN.com/",
        "uri": "https://TARGET_DOMAIN.com/",
        "name": "*.TARGET_DOMAIN.com/",
        "ipAddress": null
      }
    ]
  }
}
```
