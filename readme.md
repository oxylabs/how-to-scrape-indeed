# How to Scrape Indeed

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[![](https://dcbadge.vercel.app/api/server/eWsVUJrnG5)](https://discord.gg/Pds3gBmKMH)

Here's the process of extracting job postings from [Indeed](https://www.indeed.com/) with the help of Oxylabs [Web Scraper API](https://oxylabs.io/products/scraper-api/web?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877) and Python. To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

For the complete guide with in-depth explanations and visuals, check our [blog post](https://oxylabs.io/blog/how-to-scrape-indeed?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877).

- [What is Indeed scraping?](#what-is-indeed-scraping)
- [Project setup](#project-setup)
- [Overview of Web Scraper API](#overview-of-web-scraper-api)
- [Web Scraper API parameters](#web-scraper-api-parameters)
- [Scraping Indeed job postings](#scraping-indeed-job-postings)
- [Exporting to JSON and CSV](#exporting-to-json-and-csv)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Indeed scraping?

Scraping Indeed means collecting public job postings — title, company, location, salary where it is
shown, and the description — into structured records, so a set of listings can be analysed together
instead of read one at a time.

Indeed renders much of a results page client-side and challenges repeated automated requests, so a
plain `requests` loop stops working quickly. This tutorial builds the parser field by field and
runs it through an API that handles rendering and access, then exports the result to JSON and CSV.

> **About this section:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877) instead.

## Project setup

### Creating a virtual environment

```python
python -m venv indeed_env #Windows
python3 -m venv indeed_env #Macand Linux
```

### Activating the virtual environment

```python
.\indeed_env\Scripts\Activate#Windows
source indeed_env/bin/activate #Macand Linux
```

### Installing libraries

```python
$ pip install requests
```

## Overview of Web Scraper API

The following is an example that shows how Web Scraper API works.

```python
# scraper_api_demo.py
import requests
payload = {
    "source": "universal",
    "url": "https://www.indeed.com"
}
response = requests.post(
    url="https://realtime.oxylabs.io/v1/queries",
    json=payload,
    auth=(username,password),
)
print(response.json())
```

## Web Scraper API parameters

### Parsing the page title and retrieving results in JSON

```python
"title": {
    "_fns": [
                {
                    "_fn": "xpath_one",
                    "_args": ["//title/text()"]
                }
            ]
        }
},
```

If you send this as `parsing_instructions`, the output would be the following JSON.

```python
{ "title": "Job Search | Indeed", "parse_status_code": 12000 }
```

Note that the `parse_status_code` means a successful response.

The following code prints the title of the Indeed page.

```python
# indeed_title.py

import requests
payload = {
    "source": "universal",
    "url": "https://www.indeed.com",
    "parse": True,
    "parsing_instructions": {
        "title": {
            "\_fns": [
                        {
                            "\_fn": "xpath_one",
                            "\_args": [
                                "//title/text()"
                                ]
                        }
                    ]
                }
    },
}
response = requests.post(
    url="https://realtime.oxylabs.io/v1/queries",
    json=payload,
    auth=('username', 'password'),
)
print(response.json()['results'][0]['content'])
```

## Scraping Indeed job postings

### Selecting a job listing

```python
`.job_seen_beacon`
```

### Creating the placeholder for a job listing

```
"job_listings": {
    "_fns": [
        {
            "_fn": "css",
            "_args": [".job_seen_beacon"]
        }
    ],
    "_items": {
        "job_title": {
            "_fns": [
                {
                "_fn": "xpath_one",
                "_args": [".//h2[contains(@class,'jobTitle')]/a/span/text()"]
                }
            ]
        },
        "company_name": {
            "_fns": [
                {
                    "_fn": "xpath_one",
                    "_args": [".//span[@data-testid='company-name']/text()"]
                }
            ]
        },
```

### Adding other selectors

```json
{
  "source": "universal",
  "url": "https://www.indeed.com/jobs?q=work+from+home&l=San+Francisco%2C+CA",
  "parse": true,
  "parsing_instructions": {
    "job_listings": {
      "_fns": [
        {
          "_fn": "css",
          "_args": [".job_seen_beacon"]
        }
      ],
      "_items": {
        "job_title": {
          "_fns": [
            {
              "_fn": "xpath_one",
              "_args": [".//h2[contains(@class,'jobTitle')]/a/span/text()"]
            }
          ]
        },
        "company_name": {
          "_fns": [
            {
              "_fn": "xpath_one",
              "_args": [".//span[@data-testid='company-name']/text()"]
            }
          ]
        }
      }
    }
  }
}
```

For other data points, see the file [here](src/job_search_payload.json).

### Saving the payload as a separator JSON file

```python
# parse_jobs.py

import requests
import json
payload = {}
with open("job_search_payload.json") as f:
    payload = json.load(f)
response = requests.post(
    url="https://realtime.oxylabs.io/v1/queries",
    json=payload,
    auth=("username", "password"),
)
print(response.status_code)
with open("result.json", "w") as f:
    json.dump(response.json(), f, indent=4)
```

## Exporting to JSON and CSV

```python
# parse_jobs.py
with open("results.json", "w") as f:
    json.dump(data, f, indent=4)
df = pd.DataFrame(data["results"][0]["content"]["job_listings"])
df.to_csv("job_search_results.csv", index=False)
```

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Salary benchmarking | Advertised ranges for one role across companies and cities |
| Hiring-trend analysis | Posting volume by title, employer or region over time |
| Recruitment-market research | Which skills appear in which roles, and how often |
| Competitor headcount signals | What a named company is advertising for, and where |
| Job-board aggregation | Normalised listings feeding your own search |
| Candidate-facing alerts | New postings matching a saved query |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Is scraping Indeed legal?

Publicly visible job postings are generally collectable, but the site's terms apply and personal
data brings obligations of its own. Collect only what you need, and take legal advice for a
commercially important project.

### Which fields does this tutorial extract?

Job title and the other listing fields selected above, built one selector at a time and saved as a
reusable payload.

### Why does a plain `requests` script fail on Indeed?

Because much of the page is rendered client-side, and repeated automated requests are challenged. A
script that works once often returns an empty or challenge page afterwards.

### Can I export to something other than JSON?

Yes — the final section writes both JSON and CSV, and the CSV step is a single pandas call.

### Can I scrape more than one search at a time?

Yes. The payload is per query, so a list of queries scraped in sequence gives you one dataset.

## Learn more

- [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877) — the API parameters and variables used in this tutorial
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-indeed&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
