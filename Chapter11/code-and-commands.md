# Chapter 11: Creating and Validating Nuclei Templates with AI: commands

All commands from this chapter, grouped by section, in the order they appear in the chapter. Copied from the chapter as written. Run them only in your own lab or on systems you are authorised to test.


## Scanning individual and multiple targets with a Nuclei template

**Command 1**

```bash
nuclei -u "https://target.example.com" -t ~/nuclei-templates/http/cves/2021/CVE-2021-32478.yaml
```

**Command 2**

```bash
nuclei -list targets.txt -t ~/nuclei-templates/http/cves/2021/CVE-2021-32478.yaml
```
