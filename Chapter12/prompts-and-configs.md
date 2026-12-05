# Prompts

## Prompt 1: configuring the bb vapt model with

```text
> Understand the VA/PT bug report that is added in the knowledge, and when anyone gives the input about any type of vulnerability or bug, please generate a similar kind of professional report and give the output to the user. You can use internet or web search to find information about the bug type if required. Also give a follow-up prompt asking whether everything is OK or any changes are required.
```

## Prompt 2: generating an sql injection report from

```text
Make a report for SQL injection
```

## Prompt 3: refining an sql injection report with

```text
> Understand the VA/PT bug report that is added in the knowledge, and when anyone gives the input about any type of vulnerability or bug, please generate a similar kind of professional report and give the output to the user. You can use internet or web search to find information about the bug type if required. Ask the user for the steps to reproduce the vulnerability and add those steps to the report. Also give a follow-up prompt asking whether everything is OK or any changes are required.
```

## Prompt 4: refining an sql injection report with

```text
Choose Option 3 and add steps to reproduce where I have found a SQL Injection in testphp.vulnweb.com/idex/
```

## Prompt 5: refining an sql injection report with

```text
SELECT * FROM users WHERE username = ?;
```

## Prompt 6: generating a cross site scripting report

```text
Hey I found XSS vulnerability in the URL http://testphp.vulnweb.com/listproducts.php?cat=, generate Professional Reporter
```

## Prompt 7: generating a cross site scripting report

```text
testphp.vulnweb.com/listproducts.php?cat=
```

## Prompt 8: generating a cross site scripting report

```text
<script>alert('XSS Attack');</script>
```

## Prompt 9: correcting report prompts and handling date

```text
> Understand the VA/PT bug report that is added in the knowledge, and when anyone gives the input about any type of vulnerability or bug, please generate a similar kind of professional report and give the output to the user. You can use internet or web search to find information about the bug type if required. Always include the current date under the Report Date field. Also give a follow-up prompt asking whether everything is OK or any changes are required.
```

## Prompt 10: correcting report prompts and handling date

```text
Generate a SSRF report for https://example.com/id=1
```

## Prompt 11: correcting report prompts and handling date

```text
When a user submits information about a vulnerability or bug, respond as a comprehensive technical writer. If needed, utilize internet or web search. Always include the current date and the reported field. Additionally, provide clear follow-up prompts.
```
