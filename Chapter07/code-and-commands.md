# Chapter 7: AI-Assisted API Testing with Postman: commands

All commands from this chapter, grouped by section, in the order they appear in the chapter. Copied from the chapter as written. Run them only in your own lab or on systems you are authorised to test.


## Launching the vAPI backend and configuring Postman environments

**Command 1**

```bash
docker-compose up -d
```

**Command 2**

```bash
docker-compose up -d
```

**Command 3**

```bash
git clone https://github.com/roottusk/vapi.git
```

**Command 4**

```bash
docker ps
```


## Collecting and downloading JavaScript files

**Command 5**

```bash
waybackurls TARGET_DOMAIN.com | grep iE '\.js' | tee TARGET_DOMAIN-js.txt
```

**Command 6**

```bash
waybackurls TARGET_DOMAIN.com | grep -iE '\.js' | tee TARGET_DOMAIN-js.txt
```

**Command 7**

```bash
ls
```

**Command 8**

```bash
grep: .js: No such file or directory
```

**Command 9**

```bash
cat TARGET_DOMAIN-js.txt | wc -l
```

**Command 10**

```bash
cat TARGET_DOMAIN-js.txt| while read host do;do curl -sk "$host" --insecure;
done
```

**Command 11**

```bash
cat TARGET_DOMAIN-js.txt| while read host do;do wget "$host";done
```
