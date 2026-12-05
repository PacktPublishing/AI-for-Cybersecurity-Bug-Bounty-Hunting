# Chapter 1: Bug Bounty Strategy and Program Selection: code and commands

All code, configs and commands from this chapter, grouped by section, in the order they appear in the chapter. Copied from the chapter as written. Run only in your own lab or on systems you are authorised to test.


## Building effective and responsible bug bounty practice


## Applying creative thinking to AI-assisted bug hunting


## Building efficiency through scripting and deliberate practice


## Expanding vulnerability coverage beyond preferred bug categories


## Writing clear impact-focused reports for triagers


## Contributing tools and knowledge to the security community


## Respecting target limits when validating impact


## Planning AI-assisted reconnaissance and reporting workflows


## Using AI to discover hidden attack surface during reconnaissance


## Using AI to produce evidence-based vulnerability reports


## Discovering less-crowded bug bounty programs


## Comparing bug bounty platforms for program selection


## Searching job portals for undisclosed bug bounty programs


## Tracing a Company A program from hiring data to public launch


## Validating programs and extracting scope data


## Verifying programs discovered through security job postings


## Parsing public program repositories to identify in-scope assets

**Block 1**

```
[
  {
    "name": "Company E, Inc.",
    "url": "https://target_domain/engagements/company_e",
    "allows_disclosure": true,
    "managed_by_platform_a": true,
    "safe_harbor": "full",
    "max_payout": 3500,
    "targets": {
      "in_scope": [
        {
          "type": "website",
          "target": "https://target_domain/",
          "uri": "https://target_domain/",
          "name": "target_domain",
          "ipAddress": null
        },
        {
          "type": "other",
          "target": "https://apps.target_domain/us/app/company-e/id883324671",
          "uri": "https://apps.target_domain/us/app/company-e/id883324671",
          "name": "Company E for iOS",
          "ipAddress": null
        },
        {
          "type": "api",
          "target": "https://graphql.target_domain",
          "uri": "https://graphql.target_domain",
          "name": "https://graphql.target_domain",
          "ipAddress": null
        },
        {
          "type": "other",
          "target": "https://play.target_domain/store/apps/details?id=com.company_e.android&hl=en_US",
          "uri": "https://play.target_domain/store/apps/details?id=com.company_e.android&hl=en_US",
          "name": "Company E for Android",
          "ipAddress": null
        },
        {
          "type": "website",
          "target": "https://www.target_domain/",
          "uri": "https://www.target_domain/",
          "name": "https://www.target_domain/",
          "ipAddress": ""
        },
        {
          "type": "website",
          "target": "https://www.target_domain/",
          "uri": "https://www.target_domain/",
          "name": "https://www.target_domain/",
          "ipAddress": ""
        }
      ],
      "out_of_scope": [
        {
          "type": "website",
          "target": "share.target_domain",
          "uri": "",
          "name": "share.target_domain",
          "ipAddress": ""
        },
        {
          "type": "website",
          "target": "grow.target_domain",
          "uri": "",
          "name": "grow.target_domain",
          "ipAddress": ""
        }
      ]
    }
  }
]
```

**Block 2**

```
{
  "type": "website",
  "target": "https://target_domain/",
  "uri": "https://target_domain/",
  "name": "*.target_domain/",
  "ipAddress": null
}
```

**Block 3**

```
{
  "type": "other",
  "target": "https://apps.target_domain/us/app/company-e/id883324671",
  "uri": "https://apps.target_domain/us/app/company-e/id883324671",
  "name": "Company E for iOS",
  "ipAddress": null
}
```

**Block 4**

```
{
  "type": "api",
  "target": "https://graphql.target_domain",
  "uri": "https://graphql.target_domain",
  "name": "https://graphql.target_domain",
  "ipAddress": null
}
```

**Block 5**

```
{
  "type": "other",
  "target": "https://play.target_domain/store/apps/details?id=com.company_e.android&hl=en_US",
  "uri": "https://play.target_domain/store/apps/details?id=com.company_e.android&hl=en_US",
  "name": "Company E for Android",
  "ipAddress": null
}
```

**Block 6**

```
[
  {
    "type": "website",
    "target": "https://www.target_domain/",
    "uri": "https://www.target_domain/",
    "name": "https://www.target_domain/",
    "ipAddress": ""
  },
  {
    "type": "website",
    "target": "https://www.target_domain/",
    "uri": "https://www.target_domain/",
    "name": "https://www.target_domain/",
    "ipAddress": ""
  }
]
```

**Block 7**

```
[
  {
    "type": "website",
    "target": "share.target_domain",
    "uri": "",
    "name": "share.target_domain",
    "ipAddress": ""
  },
  {
    "type": "website",
    "target": "grow.target_domain",
    "uri": "",
    "name": "grow.target_domain",
    "ipAddress": ""
  }
]
```

**Block 8**

```
target_domain
apps.target_domain
graphql.target_domain
www.target_domain
www.target_domain
```


## Summary
