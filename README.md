# RocketReach Scraper

![banner](https://i.ibb.co/TxXKqpFH/rocketreach-cover.png)

The **RocketReach Company & Contact Scraper** is an Apify actor that helps you extract rich business profiles and top employee contacts from [RocketReach](https://rocketreach.co), a leading platform for B2B data and business intelligence. This actor is designed to collect **company information and key contacts** for your business development, sales, or research needs.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-e6VoU6bkjZphhbEcm-hYZSczcAxn-256b02116751b8f09181f7011a92d9ece90ade6a.png" alt="RocketReach Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/rocketreach-pr-226" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


---


## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.5` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `rocketreach-pr-226` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## ✨ Key Features

- 🏢 Extract detailed **company profiles** (description, industry, revenue, address, website, etc.)
- 👤 Get **top employee contacts** with names, titles, locations, emails, and phone numbers
- 🏷️ Gather business intelligence: technologies, competitors, SIC/NAICS codes, and more

---

## 💡 Why It's Important

RocketReach is a trusted source for accurate B2B data, used by sales, marketing, and research teams worldwide. With this actor, you can:

- Build targeted prospect lists for outreach
- Enrich your CRM with up-to-date company and contact data
- Analyze competitors and market segments
- Power business intelligence and lead generation workflows

---

## 👤 Who Is It For?

This actor is a perfect tool for:

- 🧑‍💼 Sales and business development teams
- 📊 Market researchers and analysts
- 🤝 Recruiters and talent sourcers
- 🛠️ Developers building B2B data solutions

---

## 🚀 Business Use Cases

- **Lead Generation:** Instantly build lists of decision-makers and company profiles for outreach.
- **Market Research:** Analyze company size, industry, and technology stack for competitive intelligence.
- **CRM Enrichment:** Keep your sales and marketing databases up to date with fresh RocketReach data.
- **Recruitment:** Find and contact top talent at your target companies.

---

## 🛠 Input Schema

```json
{
  "query": "Orange", // Required: company name or keyword
  "maxItems": 10 // Default is 10
  "proxyConfiguration": {
      "useApifyProxy": true
  }
}
```

---

## 📦 Output Schema

- We get two output examples

1. Result that fetches company details (type: `company`)

```json
{
  "type": "company",
  "id": "48068513",
  "title": "Vodafone Australia Information",
  "header": "Vodafone Australia Information",
  "description": "Vodafone Australia is a Telecommunications, Telephony & Wireless, and Telecommunications Service Providers company located in North Sydney, New South Wales with $15 million in revenue and 146 employees. Find top employees, contact details and business statistics at RocketReach.",
  "metaKeywords": "Vodafone Australia revenue, Vodafone Australia overview, Vodafone Australia summary, Vodafone Australia profile, Vodafone Australia address, Vodafone Australia hq, Vodafone Australia location, Vodafone Australia phone, Vodafone Australia funding, Vodafone Australia email format, Vodafone Australia emails, Vodafone Australia company emails, Vodafone Australia corporate emails, Vodafone Australia business emails, find Vodafone Australia emails, find Vodafone Australia contacts",
  "image": "https://images.weserv.nl/?url=https://d1hbpr09pwz0sk.cloudfront.net/logo_url/vodafone-australia-72a031a9",
  "url": "https://rocketreach.co/vodafone-australia-profile_b5ccd543f42e0af0",
  "socialLinks": [
    {
      "name": "Vodafone Australia's facebook",
      "url": "https://www.facebook.com/vodafoneau"
    },
    {
      "name": "Vodafone Australia's twitter",
      "url": "https://twitter.com/VodafoneAU"
    },
    {
      "name": "Vodafone Australia's linkedin",
      "url": "https://www.linkedin.com/company/vodafoneaustralia"
    },
    {
      "name": "Vodafone Australia's crunchbase",
      "url": "https://www.crunchbase.com/organization/vodafone-australia"
    }
  ],
  "summary": "Vodafone is one of the largest mobile providers in Australia, with more than 5.3 million customers, retail stores around the country, and a state-of-the-art customer care centre in Tasmania. \r\n\r\nAt Vodafone, we want to try to make things work differently for our customers, from simple plans, to $5 Roaming, to ending ‘bill shock’. It’s our mission to change how the mobile industry works.\r\n\r\nWorking for Vodafone means you will be part of a global family. To join our team, check out our Careers Page",
  "website": "https://www.vodafone.com.au",
  "ticker": {
    "name": "VOD",
    "url": ""
  },
  "revenue": "$15 million",
  "funding": "$4.9 billion",
  "employees": "234",
  "founded": "1992",
  "address": "Level 1, 177 Pacific Highway, North Sydney, New South Wales 2060, AU",
  "addressMapUrl": "https://rocketreach.co/https://www.google.com/maps?q=Level%201%2C%20177%20Pacific%20Highway%2C%20North%20Sydney%2C%20New%20South%20Wales%202060%2C%20AU",
  "phone": "+61 1300 650 410",
  "fax": "+44 1635 238080",
  "technologies": [
    {
      "name": "HTML",
      "url": "https://rocketreach.co/cl/companies-using-html_003"
    },
    {
      "name": "Twitter",
      "url": "https://rocketreach.co/cl/companies-using-twitter_003"
    }
  ],
  "industry": [
    "Telecommunications",
    "Telephony & Wireless",
    "Telecommunications Service Providers",
    "Mobile Telecommunications",
    "Hardware",
    "Other Communications and Networking",
    "Mobile Broadband",
    "Smart Phones",
    "Tablets",
    "Enterprise Telecommunications Solutions",
    "Mobile Application Development",
    "Mobile Advertising",
    "Mobile Content Development"
  ],
  "webRank": "15672",
  "webVisits": "4 Million",
  "tableKeywords": [
    {
      "name": "Telecommunications",
      "url": "https://rocketreach.co/cl/telecommunications-companies_004"
    },
    {
      "name": "Cellular Network",
      "url": "https://rocketreach.co/cl/cellular-network-companies_004"
    }
  ],
  "competitors": [
    {
      "name": "Singtel",
      "url": "https://rocketreach.co/singtel-profile_b5c60d04f42e0c51"
    },
    {
      "name": "iiNet",
      "url": "https://rocketreach.co/iinet-profile_b5c62da0f42e0ca7"
    }
  ],
  "sic": [
    {
      "name": "SIC Code 48 Companies",
      "url": "https://rocketreach.co/cl/sic-code-48-companies_001"
    },
    {
      "name": "SIC Code 481 Companies",
      "url": "https://rocketreach.co/cl/sic-code-481-companies_001"
    }
  ],
  "naics": [
    {
      "name": "NAICS Code 517 Companies",
      "url": "https://rocketreach.co/cl/naics-code-517-companies_002"
    },
    {
      "name": "NAICS Code 51 Companies",
      "url": "https://rocketreach.co/cl/naics-code-51-companies_002"
    }
  ],
  "topEmployees": [
    {
      "name": "Liam Elliott",
      "title": "Senior Marketing Manager\n         at Vodafone Australia",
      "location": "Sydney, NSW, AU",
      "profileUrl": "https://rocketreach.co/liam-elliott-email_66152597",
      "imageUrl": "https://images.weserv.nl/?url=https://d2gjqh9j26unp0.cloudfront.net/profilepic/102bad0a215d1e82416839335856940e",
      "emailCount": 2,
      "emailDomains": ["tpgtelecom.com.au", "vodafone.com.au"],
      "phoneCount": 5,
      "phoneNumbers": [
        "650832XXXX",
        "510406XXXX",
        "510531XXXX",
        "415531XXXX",
        "510482XXXX"
      ]
    }
  ]
}
```

2. Result that fetches persons details (type: `person`)

```json
{
  "type": "person",
  "id": "111343641",
  "title": "Samia B Email",
  "jobTitle": "VP Business Development and Sales Latin-America, Caribbean, Spain, Portugal\n                \n                @\n                \n                    \n                    \n                        CompoSecure",
  "header": "Samia B Email & Phone Number | CompoSecure VP Business Development and Sales Latin-America, Caribbean, Spain, Portugal Contact Information",
  "description": "Get Samia B's email address (s******@composecure.com) and phone number () at RocketReach. Get 5 free searches.",
  "metaKeywords": "Samia B email address, Samia B phone number, email search, email lookup, email address lookup",
  "image": "https://images.weserv.nl/?url=https://s3.amazonaws.com/media.mixrank.com/profilepic/2cd67f9ec958cc1abb07ce827bcce2e8",
  "url": "https://rocketreach.co/samia-b-email_111343641",
  "companyName": "CompoSecure",
  "companyUrl": "https://rocketreach.co/composecure-profile_b54aed90f67c6617",
  "location": "Mexico",
  "education": [
    {
      "institution": "IPADE Business School",
      "degree": "Masters (Management)",
      "period": "2010 - 2011"
    },
    {
      "institution": "TECNOLÓGICO DE MONTERREY",
      "degree": "Master of Arts (Management)",
      "period": "2002 - 2003"
    }
  ],
  "summary": "Samia B, based in Mexico, is currently a VP Business Development and Sales Latin-America, Caribbean, Spain, Portugal at CompoSecure. Samia B brings experience from previous roles at Cash2Go Inc, Excelacom, Comverse and Planet Payment. Samia B holds a 2010 - 2011 Masters in Management @ IPADE Business School. Samia B has 1 emails on RocketReach.",
  "relatedPeople": [
    {
      "name": "Jonathan Wilk",
      "title": "CEO\n         at CompoSecure",
      "location": "New York, NY, US",
      "profileUrl": "https://rocketreach.co/jonathan-wilk-email_834604",
      "imageUrl": "https://images.weserv.nl/?url=https://d1hbpr09pwz0sk.cloudfront.net/profile_pic/jonathan-wilk-e0582acc",
      "emailCount": 3,
      "emailDomains": ["composecure.com", "yahoo.com", "gmail.com"],
      "phoneCount": 1,
      "phoneNumbers": ["973564XXXX"]
    }
  ]
}
```

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: https://rocketreach.co/
