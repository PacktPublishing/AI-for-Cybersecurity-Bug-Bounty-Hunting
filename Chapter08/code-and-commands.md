# Chapter 8: Understanding WAF Rules and Evaluating Bypass Techniques: code and commands

Selected commands and configuration names from the chapter. Run only in your own lab or on systems you are authorised to test.

## Examining OWASP Core Rule Set files for XSS detection

Configuration file:

```text
REQUEST-941-APPLICATION-ATTACK-XSS.conf
```

## Testing ModSecurity protections in a live Apache application

### Install Apache

```bash
sudo apt update
sudo apt install apache2
```

### Install ModSecurity and the CRS

```bash
sudo apt install libapache2-mod-security2
sudo a2enmod security2
sudo systemctl restart apache2
```

### Download and extract the OWASP Core Rule Set

```bash
cd /etc/apache2/
sudo git clone https://github.com/coreruleset/coreruleset.git modsecurity-crs
cd modsecurity-crs
sudo cp crs-setup.conf.example crs-setup.conf
```

### Enable the CRS rules in your ModSecurity configuration

`/etc/apache2/mods-enabled/security2.conf`

```apache
IncludeOptional /etc/apache2/modsecurity-crs/crs-setup.conf
IncludeOptional /etc/apache2/modsecurity-crs/rules/*.conf
```

### Restart Apache to apply changes

```bash
sudo systemctl restart apache2
```

### Verify ModSecurity is active

```bash
sudo apachectl -M | grep security2
```

### Inspect the Apache web root

```bash
cd /var/www/html
ls
cat index.html
```

## Identifying deployed WAFs with WAFW00F

```bash
wafw00f http://localhost
```

## Inspecting blocked XSS and SQL injection requests through firewall logs

### Figure 8.2 – Monitoring firewall logs

```bash
tail -f /path/configured-by-ErrorLog
```

### XSS rule information

```text
[msg "NoScript XSS InjectionChecker: HTML Injection"]
```

```text
[severity "CRITICAL"]
[ver "OWASP_CRS/3.3.0"]
```

## Using an Ollama knowledge base for WAF analysis

### Browser method

```javascript
window.print()
```

### Model error

```text
SyntaxError: unterminated string literal (detected at line 1)
```

### Configuration file

```text
REQUEST-941-APPLICATION-ATTACK-XSS.conf
```

## Automating WAF testing through an MCP server

### Listing the available files

```bash
ls
```

### Directory listing

```text
waftest.py
event_handlers.txt
functions.txt
smart_xss_fuzzer_browser.py
special_chars.txt
```
