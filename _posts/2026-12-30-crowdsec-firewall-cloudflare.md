---
layout: post
title: "CrowdSec Firewall on Cloudflare"
description: "Blocking known attackers at the edge for free, and reporting new ones with a honeypot"
date: 2026-12-30
tags: [cloudflareWorkers, crowdSec, terraform, devSecOps, cyberSecurity]
---

# Building a CrowdSec Firewall on Cloudflare's Free Plan

*Published: December 30, 2026*

## 📝 TL;DR

Built a small **CrowdSec firewall** on Cloudflare Workers, plus a **honeypot** that gives back. Key features:
- 🛡️ **Edge blocking** of listed IPs with a `403`, on the free plan
- 🍯 **Honeypot on Azure** that reports attackers to CrowdSec
- 🚨 **Malicious IP reporting** for the attacks it catches (tested locally)
- 🔎 **Traffic analysis** of my own site by the honeypot's engine
- 🏗️ **Terraform** for the infrastructure
- 🚀 **GitHub Actions** for deployment

**Tech Stack:** Cloudflare Workers + KV, CrowdSec, AbuseIPDB, Azure App Service, Key Vault, Terraform, GitHub Actions

---

Writing this blog at the end of 2026 there has been a persistent barrage of cyber attacks on Australia businesses and institutions. Having some spare time I wanted to spend some time developing some additional protection for my domain and contribute to cyber OSS. The goal is I wanted my site to turn away known attackers before they reach it, without running a server for the job. [CrowdSec](https://www.crowdsec.net) publishes blocklists of malicious IPs, and Cloudflare Workers can check every request at the edge.

## Architecture Overview

{% mermaid %}
flowchart LR
    visitor([Visitors]) --> worker["Cloudflare Worker<br/>firewall"]
    worker -->|allowed| site[(My website)]
    worker -->|served requests| reporter["Reporting<br/>Worker"]
    reporter -->|log lines| honeypot
    bots([Attackers]) --> honeypot["Azure<br/>honeypot"]
    honeypot -->|reports| crowdsec["CrowdSec"]
    honeypot -.->|reports| abuse["AbuseIPDB"]
    crowdsec -->|blocklist| worker
    worker -->|ip sync| cf["Cloudflare KV"]
{% endmermaid %}

## A Firewall That Fits the Free Plan

CrowdSec has an [official Cloudflare bouncer](https://docs.crowdsec.net/u/bouncers/cloudflare/), and it is worth a look if you want CAPTCHA challenges. I wrote a smaller Worker so Terraform could own every resource.

The free plan allows [10 ms of CPU per run](https://developers.cloudflare.com/workers/platform/limits/), which shaped the design:

- **One big string.** The list is stored in Workers KV as one IP per line, so the sync never parses it line by line.
- **One pull a day.** CrowdSec's free Raw IP List allows [one pull every 24 hours](https://docs.crowdsec.net/u/integrations/rawiplist/). An hourly schedule retries failures.
- **Fail open.** If the lookup breaks, visitors reach the site.
- **An allowlist.** My own addresses are never blocked.

A lookup is then just a text search:

```javascript
return list.includes(`\n${ip}\n`) || inRanges(ip, ranges);
```

On my laptop, syncing 50,000 IPs took about 3 ms of CPU. That is a local benchmark, not a measurement on Cloudflare.

## Giving Back with a Honeypot

Blocking with a list only consumes other people's reports. To contribute, you need the CrowdSec Security Engine watching logs that attackers hit.

I put a decoy website and the engine in one container on an Azure App Service B1 plan. It poses as a WordPress site with fake login pages, and most other requests return "not found":

| Request | What an attacker sees |
| --- | --- |
| `/` | A home page |
| `/admin` | A login page where every attempt fails |
| `/wp-login.php` | A WordPress-style login that never succeeds |
| `/xmlrpc.php` | Another login that always fails |
| `/.git/` | What looks like an exposed repository, with no secrets in it |
| Anything else | "Not found", which is what gives probing away |

The engine reads the web server's access log with CrowdSec's nginx and WordPress rules. In local tests, it caught page probing and password guessing against both WordPress login pages. The XML-RPC one needed an extra CrowdSec scenario.

Since this app is built to be attacked, it gets very little. Its identity can read and write secrets in one Key Vault, which holds only the engine's CrowdSec credentials. A rebuilt app can then keep the same engine identity.

That is a tradeoff: someone who breaks in could tamper with that secret.

The app has a fixed, ordinary-looking name, so the firewall can work out its address without waiting for the honeypot to deploy. It also runs no SSH server: Azure's newer browser terminal does not need one.

One thing I did not expect: contributing does not add more blocklists on the free plan. It can earn a larger [Community Blocklist](https://docs.crowdsec.net/docs/central_api/community_blocklist/), but only for Security Engines, so it does not reach the Cloudflare firewall.

## Analysing My Own Domain Traffic

The honeypot only sees attackers who find it. The ones hitting my domain are more interesting.

My first attempt was a second Worker with a handful of pattern rules of its own. It worked, but it looked at one request at a time, so it could not spot probing or password guessing. Rather than rebuild CrowdSec inside a Worker, I now send the requests to the engine I already run:

{% mermaid %}
flowchart LR
    firewall["Firewall Worker"] -->|service binding| reporter["Reporting Worker"]
    reporter -->|HTTPS and shared key| engine["CrowdSec engine<br/>on the honeypot"]
    engine --> out["CrowdSec and AbuseIPDB"]
{% endmermaid %}

The Worker writes each request as an nginx log line, so CrowdSec's existing rules read it unchanged. Forwarding is off until I switch it on.

What gets sent is limited on purpose:
- **Sent:** IP, method, path, status and browser name (user agent).
- **Not sent:** query strings, which can hold tokens or personal data. Some attacks hide there, so those go unnoticed.
- **Never sent:** my own IP addresses, and requests the firewall already blocked. Otherwise an IP could be reported just for being on a list.

In local tests it banned page probing, password guessing, requests for sensitive files and a known scanner, and left a normal visitor alone.

The tradeoff is that the machine built to be attacked now sees my site's traffic, and real visitors are judged by the same rules as attackers.

## What the Code Scans Caught

I added SonarQube and turned on GitHub's AI code scanning. The AI scan found bugs in my firewall that my tests had missed:
- One malformed list entry could switch off all blocking.
- An IPv6 address written the long way never matched.
- With one Cloudflare setting turned on, listed IPv6 addresses got through.

All three are fixed and now have tests.

## Reporting to AbuseIPDB Too

CrowdSec's HTTP notification plugin can send each ban to [AbuseIPDB](https://www.abuseipdb.com) as well. The report carries the IP, a category and the scenario name, never the honeypot's address.

A false report harms someone, so there are guardrails:
- Only attacks my own engine detects are reported, not IPs from downloaded blocklists.
- My own addresses are allowlisted.
- CrowdSec's test request raises no ban, so it is not reported.

I have tested this against a stand-in for AbuseIPDB. It is not live yet.

## Testing Detections Safely

CrowdSec has a [test request](https://docs.crowdsec.net/u/getting_started/health_check/) that raises an alert without banning anyone:

```sh
curl -I https://<your-honeypot>/crowdsec-test-NtktlJHV4TfBSK3wvlhiOBnl
```

Look for it under **Alerts**, not Decisions. An allowlisted address raises nothing, so send it from another connection.

For real attack patterns, run the container locally with reporting turned off, so you never report yourself.

## Cost and Limits

The firewall runs on free tiers. The honeypot is the paid part, at roughly US$13 a month for the B1 plan, depending on region.

- The free Workers plan caps requests at 100,000 a day.
- The list blocks single IPs and ranges, not countries or networks.
- The honeypot only sees web attacks, not SSH or other ports.
- Reporting an attacker does not guarantee it appears on your blocklist.

## What's Next

The honeypot is live, and CrowdSec's test request raised an alert on it. The firewall's IP sync is working, and requests from my site now reach the engine. Next I want to watch what it flags, then investigate using AI for extra analysis of the logs and extending to Cloudflare analytics.

## Source Code

The Worker, Terraform and workflows are on GitHub: [devnomadic/CrowdSecFirewall](https://github.com/devnomadic/CrowdSecFirewall).

## 📋 Changelog

- **2027-01-02:** Added traffic analysis, code scan findings and decoy updates
- **2026-12-30:** Initial draft
