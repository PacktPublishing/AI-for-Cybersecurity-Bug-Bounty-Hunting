# Chapter 4: Connecting AI to Reconnaissance Tools with MCP: code and commands

All code and commands from this chapter, grouped by section, in the order they appear in the chapter. Copied from the chapter as written. Run them only in your own lab or on systems you are authorised to test.


## Exposing a local Ollama service remotely with ngrok

**Command 1**

```bash
brew install ngrok
```

**Command 2**

```bash
ngrok http 3000
```


## Configuring Open Web UI for OpenAPI-based MCP servers

**Command 3**

```python
@app.route('/run-httpx-tech-detection', methods=['POST'])
def run_httpx_tech_detection():
    domain = request.get_json().get('domain')
    if not domain:
        return jsonify({'error': 'Domain not provided'}), 400
    completed = subprocess.run(
        ['httpx', '-u', f'http://{domain}', '-tech-detect', '-json'],
        check=True, capture_output=True, text=True, timeout=30
    )
    tech_detection_output = completed.stdout.splitlines()
    return jsonify({'status': 'success', 'results': tech_detection_output})
```

**Command 4**

```python
from flask import Flask, request, jsonify, send_from_directory
import subprocess
import os
from flask_cors import CORS

app = Flask(__name__)
CORS(app)

def run_tool(command):
    try:
        output = subprocess.check_output(command, stderr=subprocess.STDOUT)
        result = output.decode().splitlines()
        return jsonify({'status': 'success', 'results': result})
    except subprocess.CalledProcessError as e:
        return jsonify({'status': 'error', 'output': e.output.decode()}), 500

@app.route('/run-subfinder', methods=['POST'])
def run_subfinder():
    token = os.environ.get('API_TOKEN')
    if not token or request.headers.get('Authorization') != f'Bearer {token}':
        return jsonify({'error': 'Unauthorized'}), 401
    domain = request.get_json().get('domain')
    if not domain:
        return jsonify({'error': 'Domain not provided'}), 400
    return run_tool(['subfinder', '-d', domain, '-silent'])
```

**Command 5**

```python
@app.route('/.well-known/openapi.json')
def serve_openapi():
    return send_from_directory(os.path.join(app.root_path, 'static/.well-known'), 'openapi.json')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5050)
```

**Command 6**

```bash
python3 app.py
```


## Generating an HTTPX technology-detection tool with Ollama

**Command 7**

```bash
ls
cd static
ls
```


## Troubleshooting multi-tool reconnaissance requests and server errors

**Command 8**

```bash
curl -X POST -H "Content-Type: application/json" -d '{"domain": "hacktify.in"}' http://localhost:5050/run-subfinder
curl -X POST -H "Content-Type: application/json" -d '{"domain": "<subdomain>"}' http://localhost:5050/run-httpx-tech-detection
```


## Adding active reconnaissance through a Subbrute execution route

**Command 9**

```bash
httpx -tech-detect -u apacvpn1.TARGET_DOMAIN
httpx -tech-detect -u analytics-relay.TARGET_DOMAIN
httpx -tech-detect -u turn6.usw2.vtn.cloud.TARGET_DOMAIN
```

**Command 10**

```bash
subfinder -d TARGET_DOMAIN -o output.txt
```
