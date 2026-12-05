# Prompts

## Prompt 1: launching the vapi backend and configuring

```text
Could not send request
Error: getaddrinfo ENOTFOUND {{host}}
```

## Prompt 2: uploading postman collections and api documentation

```text
> Understand this documentation thoroughly.
```

## Prompt 3: uploading postman collections and api documentation

```text
> List down the endpoints available in the API documentation.
```

## Prompt 4: uploading postman collections and api documentation

```text
If the model still does not process the PDF correctly, check the configuration for the uploaded files and change the prompt so that it uses the files appropriately. An alternative tool can then be used for the same test case.
```

## Prompt 5: switching to gpt4all for local document

```text
"192.168.4.25" - - [22/Dec/2016:16:36:26 +0300] "GET /index.php/component/search/?ordering=newest&searchphrase=any&searchword=%f0% HTTP/1.1" 200 3148 "http://192.168.4.161/DVWA" "Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.21 (KHTML, like Gecko) Chrome/41.0.2228.0 Safari/537.21"
"192.168.4.25" - - [22/Dec/2016:16:33:06 +0300] "POST /index.php/component/search/ HTTP/1.1" 200 3052 "http://192.168.4.161/DVWA" "Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.21 (KHTML, like Gecko) Chrome/41.0.2228.0 Safari/537.21"
"192.168.4.25" - - [22/Dec/2016:16:38:51 +0300] "POST /index.php/component/users/?task=registration.register HTTP/1.1" 200 237 "http://192.168.4.161/DVWA" "Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.21 (KHTML, like Gecko) Chrome/41.0.2228.0 Safari/537.21"
```

## Prompt 6: querying indexed api documentation for endpoints

```text
Hi, List all the Endpoints and Parameters for the vAPI API Documentation.
```

## Prompt 7: collecting and downloading javascript files

```text
HTTP request sent, awaiting response... 200 OK
Length: 8447 (8.2K) [application/javascript]
Saving to: ‘main.js?ts=1653778800’
 
main.js?ts=1653778800       100%[===============================================>]   8.25K  --.-KB/s    in 0s
 
2025-04-21 22:01:19 (31.3 MB/s) - ‘main.js?ts=1653778800’ saved [8447/8447]
```

## Prompt 8: collecting and downloading javascript files

```text
HTTP request sent, awaiting response... 404 Not Found
2025-04-21 22:01:19 ERROR 404: Not Found.
```

## Prompt 9: searching javascript files for secrets and

```text
Hi, can you find API secret key password token in the Available Files in the documents?
```

## Prompt 10: using a local model to map

```text
> Can you help me understand the API structure and give me the endpoints?
```

## Prompt 11: using a local model to map

```text
GET /api/v1/data       Retrieves a list of available datasets.
GET /api/v1/data/:id   Retrieves detailed information about a specific dataset with the given ID.
POST /api/v1/data/     Creates a new dataset with the provided data.
```

## Prompt 12: using a local model to map

```text
> Excellent, List down the entire list of endpoints in a list format.
```

## Prompt 13: expanding the testing knowledge base with

```text
> I want to do clickjacking. Give me the script or code, or generate a payload.
```

## Prompt 14: generating postbot scripts for request level

```text
Hi, Test the current Request for XSS.
```

## Prompt 15: testing requests against owasp api issues

```text
Test all OWASP Top 10 issues for the current request
```

## Prompt 16: testing requests against owasp api issues

```text
const requestData = pm.request.json();
 
pm.expect(requestData.username).to.not.match(/<script>.*<\/script>/, "Username should not contain XSS vulnerabilities");
pm.expect(requestData.name).to.not.match(/<script>.*<\/script>/, "Name should not contain XSS vulnerabilities");
pm.expect(requestData.course).to.not.match(/<script>.*<\/script>/, "Course should not contain XSS vulnerabilities");
The generated script also checks for values associated with broken authentication and session management:
pm.test("Request data does not contain Broken Authentication and Session Management vulnerabilities", function () {
    const responseData = pm.response.json();
 
    pm.expect(responseData).to.be.an('object');
    pm.expect(responseData).to.not.have.any.keys('token', 'sessionID', 'password', 'secret', 'authToken');
});
```

## Prompt 17: testing requests against owasp api issues

```text
pm.test("Request data does not contain Insecure Direct Object References vulnerabilities", function () {
    const requestData = pm.request.json();
 
    pm.expect(requestData).to.be.an('object');
    pm.expect(requestData).to.not.have.any.keys('id', 'password', 'admin');
});
```

## Prompt 18: testing requests against owasp api issues

```text
Request data does not contain XSS vulnerability
```

## Prompt 19: testing requests against owasp api issues

```text
ReferenceError: responseBody is not defined
TypeError: pm.request.json is not a function
```

## Prompt 20: testing requests against owasp api issues

```text
Check for XSS vulnerabilities in the current request.
Postbot generates a replacement XSS test.
// Test to check for XSS vulnerabilities in the response
pm.test("Check for XSS vulnerabilities in the response", function() {
    var responseData = pm.response.json();
 
    for (var key in responseData) {
        if (typeof responseData[key] === 'string') {
            pm.expect(responseData[key]).to.not.include('<script>');
        }
    }
});
```

## Prompt 21: applying vulnerability prompts across requests and

```text
> Check for XSS in this request.
```

# Configs

## Config 1: sending vapi requests and troubleshooting authentication

```json
{
  "username": "user1",
  "name": "user1",
  "course": "APIHacking",
  "password": "root"
}
```

## Config 2: sending vapi requests and troubleshooting authentication

```json
{
  "username": "user1",
  "name": "user1",
  "course": "APIHacking",
  "password": "root"
}
```

## Config 3: sending vapi requests and troubleshooting authentication

```json
{
  "username": "user2",
  "name": "user2",
  "course": "APIHacking",
  "password": "root"
}
```

## Config 4: sending vapi requests and troubleshooting authentication

```json
{
  "username": "user3",
  "name": "user2",
  "course": "APIHacking",
  "password": "root"
}
```
