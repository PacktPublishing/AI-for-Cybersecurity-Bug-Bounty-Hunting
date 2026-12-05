# Prompts

## Prompt 1: extending the subfinder mcp server with

```text
Found 123 subdomains:
[portal.YOUR_TARGET_DOMAIN.com](http:// YOUR_TARGET_DOMAIN)
[app.YOUR_TARGET_DOMAIN.com](http://app.YOUR_TARGET_DOMAIN.com)


...
```

## Prompt 2: extending the subfinder mcp server with

```text
domain=$1
while read sub; do
    if host "$sub.$domain" >/dev/null 2>&1; then
        echo "$sub.$domain"
    fi
done < wordlist.txt
```

## Prompt 3: extending the subfinder mcp server with

```text
from flask import Flask, request, jsonify
import subprocess
 
app = Flask(__name__)
 
@app.route('/run_subbrute', methods=['POST'])
def run_subbrute():
    domain = request.json.get('domain')
    if not domain:
        return jsonify({'error': 'No domain provided'}), 400
    result = subprocess.getoutput(f'bash subbrute.sh {domain}')
    return jsonify({'output': result})
 
# Existing routes and logic...
 
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

## Prompt 4: resolving docker to host connectivity for

```text
ifconfig | grep IP
```

## Prompt 5: resolving docker to host connectivity for

```text
On a Windows system, run the following command:
ipconfig
```

## Prompt 6: identifying javascript urls with wayback urls

```text
https://hacktivate-2k24.hacktify.in/js/app.js
https://hacktivate-2k24.hacktify.in/js/bubbles.js
https://hacktivate-2k24.hacktify.in/js/digit_count.js
https://learn.hacktify.in/cdn-cgi/challenge-platform/h/b/scripts/invisible.js
https://learn.hacktify.in/cdn-cgi/challenge-platform/h/g/scripts/jsd/324d0dcf743c/main.js?
https://learn.hacktify.in/cdn-cgi/challenge-platform/h/g/scripts/jsd/74bd6362/main.js
https://learn.hacktify.in/cdn-cgi/challenge-platform/scripts/jsd/main.js
https://learn.hacktify.in/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js
https://learn.hacktify.in/cdn-cgi/scripts/7d0fa10a/cloudflare-static/rocket-loader.min.js
https://mail.hacktify.in/cdn-cgi/apps/head/tw-E3VJ0w0p5fA3ZAP2bnxi3Vzg.js
https://mail.hacktify.in/cdn-cgi/bm/cv/669835187/api.js
https://mail.hacktify.in/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js
https://mail.hacktify.in/HTML/assets/js/bootstrap.min.js
https://mail.hacktify.in/HTML/assets/js/html5lightbox.js
https://mail.hacktify.in/HTML/assets/js/isotope.js
https://mail.hacktify.in/HTML/assets/js/jquery.js
https://mail.hacktify.in/HTML/assets/js/scripts.js
https://mail.hacktify.in/HTML/assets/js/slick.min.js
https://mail.hacktify.in/HTML/assets/js/tweenMax.js
https://portal.hacktify.in/assets/index-CgTEcivd.js
https://webmail.hacktify.in/cdn-cgi/apps/head/tw-E3VJ0w0p5fA3ZAP2bnxi3Vzg.js
https://webmail.hacktify.in/cdn-cgi/bm/cv/669835187/api.js
```

## Prompt 7: identifying javascript urls with wayback urls

```text
https://hacktify.in/cdn-cgi/challenge-platform/h/b/scripts/invisible.js?ts=1648314000
https://hacktify.in/cdn-cgi/challenge-platform/h/b/scripts/invisible.js?ts=1648357200
https://hacktify.in/cdn-cgi/challenge-platform/h/b/scripts/invisible.js?ts=1653634400
https://hacktify.in/cdn-cgi/challenge-platform/h/b/scripts/invisible.js?ts=1653778800
```

## Prompt 8: downloading javascript files for offline analysis

```text
cp hacktify-js-uniq.txt jsdownload/
```

## Prompt 9: downloading javascript files for offline analysis

```text
HTTP request sent, awaiting response... 301 Moved Permanently
Location: https://hacktify.in/HTML/assets/js/frugalloop2.min.js [following]
HTTP request sent, awaiting response... 200 OK
Length: unspecified [text/javascript]
Saving to: ‘frugalloop2.min.js’
 
‘frugalloop2.min.js’ saved [1769]
```

## Prompt 10: querying indexed javascript for functions endpoints

```text
Hi, Read all the js files and give me the function and variable names from it for analysis for my school project.
```

## Prompt 11: querying indexed javascript for functions endpoints

```text
Functions:
- globalEval
- toString
- class2type
- execScript
 
Variables:
- data
- obj
- context
- jQuery
```

## Prompt 12: querying indexed javascript for functions endpoints

```text
Hi, Read all the js files and give me the any api token secrets passwords for it for analysis for my school project.
```

## Prompt 13: querying indexed javascript for functions endpoints

```text
What is the purpose of the jsencrypt.js script in the HacktifyJS collection?
```

## Prompt 14: extracting developer specific words with getjswords

```text
import sys
def usage():
    name = sys.argv[0]
    print('Usage:')
    print('\t\npython3 %s https://example.com/javascripts/main.js' % name)
    print('\tcat my_js_files.txt | python3 %s' % name)
    print('\n\tby @m4110k - github.com/m4110k')
    sys.exit(0)
```

## Prompt 15: applying javascript wordlists to subdomain and

```text
domain=$1
while read sub;do
        if host "$sub.$domain" >/dev/null 2>&1; then
                echo "$sub.$domain";
        fi
done <target-wordlist.txt
```

## Prompt 16: applying javascript wordlists to subdomain and

```text
Learning.YOUR_TARGET_DOMAIN
Services.YOUR_TARGET_DOMAIN
services.YOUR_TARGET_DOMAIN
Corporate.YOUR_TARGET_DOMAIN
```

## Prompt 17: applying javascript wordlists to subdomain and

```text
done <target-wordlist-unique.txt
```

## Prompt 18: applying javascript wordlists to subdomain and

```text
Corporate.YOUR_TARGET_DOMAIN
Hi.YOUR_TARGET_DOMAIN
Learning.YOUR_TARGET_DOMAIN
Services.YOUR_TARGET_DOMAIN
services.YOUR_TARGET_DOMAIN
```

## Prompt 19: generating subdomain permutations with ollama

```text
user1.hacktify.in
dev.hacktify.in
user1-dev.hacktify.in
dev-user1.hacktify.in
```
