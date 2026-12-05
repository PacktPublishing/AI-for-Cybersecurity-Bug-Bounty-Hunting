# Chapter 6: JavaScript Analysis and Vulnerability Validation: commands

All commands from this chapter, grouped by section, in the order they appear in the chapter. Copied from the chapter as written. Run them only in your own lab or on systems you are authorised to test.


## Extending the Subfinder MCP server with reconnaissance scripts

**Command 1**

```bash
subfinder -d YOUR_TARGET_DOMAIN -o output.txt
```

**Command 2**

```bash
ls
```


## Identifying JavaScript URLs with Wayback URLs and URL filtering

**Command 3**

```bash
waybackurls hacktify.in | grep -iE '\.js' | tee hacktifyjs.txt
```

**Command 4**

```bash
waybackurls  | grep -iE '\.js' | grep -vi '\.json' | tee hacktify-js.txt
```

**Command 5**

```bash
cat hacktify-js.txt | sort -u | uniq | wc -l
```

**Command 6**

```bash
cat hacktify-js.txt | sed 's/\.js.*//'
```

**Command 7**

```bash
cat hacktify-js.txt | sed -E 's/(\.js)(\?.*|#.*)?$/\1/' | sort -u | uniq | wc -l
```


## Downloading JavaScript files for offline analysis

**Command 8**

```bash
mkdir jsdownload
```

**Command 9**

```bash
cd jsdownload
```

**Command 10**

```bash
cat hacktify-js-uniq.txt | while read host; do wget $host; done
```


## Building a larger bank-target JavaScript collection

**Command 11**

```bash
cat target/domains.txt | waybackurls | grep -i '\.js' | grep -vi '\.json' | tee target-js.txt
```

**Command 12**

```bash
cat target-js.txt | sort -u > target-js-unique.txt
```

**Command 13**

```bash
cat target-js-unique.txt | while read host; do wget $host; done
```


## Extracting developer-specific words with getjswords

**Command 14**

```bash
python3 getjswords.py https://example.com/javascripts/main.js
```

**Command 15**

```bash
python3 getjswords.py jsdownload/main.js
```

**Command 16**

```bash
cat hacktifyjs.txt | python3 getjswords.py
```


## Applying JavaScript wordlists to subdomain and content discovery

**Command 17**

```bash
cat target-js-unique.txt | python3 getjswords.py
```

**Command 18**

```bash
cat target-js-unique.txt | python3 getjswords.py | tee target-wordlist.txt
```

**Command 19**

```bash
cat target-wordlist.txt
```

**Command 20**

```bash
cat target-wordlist.txt|wc -l
```

**Command 21**

```bash
./subbrute.sh YOUR_TARGET_DOMAIN
```

**Command 22**

```bash
./subbrute.sh YOUR_TARGET_DOMAIN
```

**Command 23**

```bash
cat target-wordlist.txt | sort -u | uniq | wc -l
```

**Command 24**

```bash
cat target-wordlist.txt | sort -u | uniq | tee target-wordlist-unique.txt
```
