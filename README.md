# Track a website’s position in Google organic results

After a landing-page update, you want to know whether people searching for a particular term can find the page. A useful observation includes the query, country, language, capture time, and URL that ranked. A position on its own leaves you guessing which page or market changed.

This Ace Data Cloud tutorial adapts our [daily SEO monitoring article](https://platform.acedata.cloud/blog/serp-api-daily-seo-rank-monitor?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=serp_rank_monitor_readme_source_blog) into a single-keyword Python example. It requests the first 10 organic results for US English, finds the highest-ranked page on your domain or its subdomains, and appends the observation to a local JSON Lines file.

## Run one observation

Use Python 3.9 or later and an Ace Data Cloud API token with access to Google SERP. Set the token in the environment variable `ACEDATACLOUD_API_TOKEN`. Each invocation makes one API request. [Google SERP API reference](https://platform.acedata.cloud/documents/serp-google?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=serp_rank_monitor_readme_docs)

Save the following as `rank_check.py`.

```python
import argparse
import json
import os
from datetime import datetime, timezone
from urllib.error import HTTPError, URLError
from urllib.parse import urlsplit
from urllib.request import Request, urlopen


def observe(query, domain, token):
    params = {"query": query, "type": "search", "country": "us",
              "language": "en", "page": 1, "number": 10}
    record = {
        "checked_at": datetime.now(timezone.utc).isoformat(),
        "domain": domain, "request": params, "status": "error",
    }
    request = Request(
        "https://api.acedata.cloud/serp/google",
        data=json.dumps(params).encode("utf-8"),
        headers={"Authorization": f"Bearer {token}",
                 "Content-Type": "application/json", "Accept": "application/json"},
        method="POST",
    )
    try:
        with urlopen(request, timeout=30) as response:
            payload = json.load(response)
        if not isinstance(payload, dict) or not isinstance(payload.get("organic"), list):
            raise ValueError("Missing or invalid organic results")
        matches = []
        for result in payload["organic"]:
            if not isinstance(result, dict):
                raise ValueError("Invalid organic result")
            position, url = result.get("position"), result.get("link")
            if type(position) is not int or position < 1 or not isinstance(url, str):
                raise ValueError("Invalid position or link")
            parts = urlsplit(url)
            if parts.scheme not in ("http", "https") or not parts.hostname:
                raise ValueError("Invalid result URL")
            host = parts.hostname.lower().rstrip(".")
            if host == domain or host.endswith("." + domain):
                matches.append((position, url))

        record["returned"] = len(payload["organic"])
        if matches:
            record["position"], record["url"] = min(matches)
            record["status"] = "found"
        else:
            record["status"] = "not_found_in_response"
    except HTTPError as exc:
        record["error"] = f"HTTP {exc.code}"
    except (URLError, TimeoutError, ValueError) as exc:
        record["error"] = type(exc).__name__
    return record


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("query")
    parser.add_argument("domain", help="Target hostname, e.g. example.com")
    args = parser.parse_args()
    token = os.environ.get("ACEDATACLOUD_API_TOKEN")
    if not token:
        parser.error("Set ACEDATACLOUD_API_TOKEN in your environment")
    result = observe(args.query, args.domain.lower().rstrip("."), token)
    line = json.dumps(result, ensure_ascii=False)
    with open("rank-history.jsonl", "a", encoding="utf-8") as history:
        history.write(line + "\n")
    print(line)
    raise SystemExit(1 if result["status"] == "error" else 0)
```

Replace the example query and hostname with the keyword and site you want to follow. Use the same pair on subsequent runs.

```sh
python3 rank_check.py "x402 protocol documentation" x402.org
```

## Interpret the history

| Status | How to use the observation |
| --- | --- |
| `found` | Read `position` and `url` together. If another landing page from the same domain starts ranking, the URL shows the change. |
| `not_found_in_response` | The request succeeded and none of the `returned` organic results matched the domain. Leave the position empty. |
| `error` | The request or response could not be used. The script records the error and exits with status 1 so a scheduler can flag the gap. |

Compare two positions only when both records say `found` and their domain and request settings match. A move from 8 to 5 is a three-position rise in that sample. When a later observation has no match, report that the domain dropped out of the returned results. The actual position beyond that window is unknown.

For a larger keyword list, the original guide covers storing the full response in SQLite and estimating requests across keywords, markets, and pages. [Original Ace Data Cloud article](https://platform.acedata.cloud/blog/serp-api-daily-seo-rank-monitor?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=serp_rank_monitor_readme_source_blog)
