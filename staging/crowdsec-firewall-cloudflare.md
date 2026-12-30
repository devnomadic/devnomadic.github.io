---
layout: post
title: "CrowdSec Firewall on Cloudflare"
description: "Blocking known attackers at the edge for free, and reporting new ones with a honeypot"
date: 2026-12-30
sitemap: false
tags: [cloudflareWorkers, crowdSec, terraform, devSecOps, cyberSecurity]
---

# Building a CrowdSec Firewall on Cloudflare's Free Plan

*Published: December 30, 2026*

## 📝 TL;DR

Built a small **CrowdSec firewall** on Cloudflare Workers, plus a **honeypot** that gives back. Key features:
- 🛡️ **Edge blocking** of listed IPs with a `403`, on the free plan
- 🍯 **Honeypot on Azure** that reports attackers to CrowdSec
- 🚨 **AbuseIPDB reporting** for the attacks it catches (tested locally)
- 🏗️ **Terraform** for the infrastructure
- 🚀 **GitHub Actions** for deployment

**Tech Stack:** Cloudflare Workers + KV, CrowdSec, AbuseIPDB, Azure App Service, Key Vault, Terraform, GitHub Actions

---

Writing this blog at the end of 2026 there has been a persistent barrage of cyber attacks on Australia businesses and institutions. Having some spare time I wanted to spend some time developing some additional protection for my domain and contribute to cyber OSS. The goal is I wanted my site to turn away known attackers before they reach it, without running a server for the job. [CrowdSec](https://www.crowdsec.net) publishes blocklists of malicious IPs, and Cloudflare Workers can check every request at the edge.

## Architecture Overview

{% mermaid %}
flowchart TB
    visitor([Visitor])
    bots([Scanners and bots])
    site[(My website)]

    subgraph cf["Cloudflare"]
        worker["Worker<br/>blocks listed IPs"]
        cron["Cron trigger<br/>hourly"]
        kv[("Workers KV<br/>blocklist")]
        r2[("R2<br/>Terraform state")]
    end

    subgraph az["Azure"]
        app["App Service B1<br/>decoy site + CrowdSec engine"]
        vault[("Key Vault<br/>engine credentials")]
    end

    crowdsec["CrowdSec"]
    abuse["AbuseIPDB"]
    gha["GitHub Actions<br/>+ Terraform"]

    visitor --> worker
    worker -->|listed IP: 403| visitor
    worker -->|otherwise| site
    cron --> worker
    worker <--> kv
    worker -->|pull at most daily| crowdsec

    bots --> app
    app <-->|managed identity| vault
    app -->|attack signals| crowdsec
    app -.->|ban reports| abuse

    gha -.->|deploys| cf
    gha -.->|deploys| az
    gha -.->|state| r2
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

I put a decoy website and the engine in one container on an Azure App Service B1 plan. It serves fake login pages, and everything else returns "not found". In local tests, the engine caught page probing, WordPress password guessing and login brute force.

Since this app is built to be attacked, it gets very little. Its identity can read and write secrets in one Key Vault, which holds only the engine's CrowdSec credentials. A rebuilt app can then keep the same engine identity.

That is a tradeoff: someone who breaks in could tamper with that secret.

The app's address has a random ending that changes only when I ask, by changing one variable and redeploying.

One thing I did not expect: contributing does not add more blocklists on the free plan. It can earn a larger [Community Blocklist](https://docs.crowdsec.net/docs/central_api/community_blocklist/), but only for Security Engines, so it does not reach the Cloudflare firewall.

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

## Lessons Learned

### 1. Empty settings give vague errors

A missing GitHub variable surfaced as a confusing Terraform message. The workflows now list every missing value up front.

### 2. New container packages are private

Azure could not pull the image, and the site returned 503 until I made the package public.

### 3. Blocklists attach to a target

I first subscribed mine to the honeypot engine, where they did nothing for the firewall. They belong on the Raw IP List integration.

### 4. GitHub's sign-in format changed

Newer repositories include numeric IDs in the [identity Azure checks](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-github-immutable-subjects).

### 5. AI-assisted development

I built this with **Claude Code**, which wrote the Worker, Terraform and workflows, and helped me debug the deployment.

## Cost and Limits

The firewall runs on free tiers. The honeypot is the paid part, at roughly US$13 a month for the B1 plan, depending on region.

- The free Workers plan caps requests at 100,000 a day.
- The list blocks single IPs and ranges, not countries or networks.
- The honeypot only sees web attacks, not SSH or other ports.
- Reporting an attacker does not guarantee it appears on your blocklist.

## What's Next

The honeypot is enrolled and waiting for its first alert. My next step is confirming the firewall's first sync and reporting is working correctly. I then want to investigate using AI to perform additional analysis on the honeypot logs.

## Source Code

The Worker, Terraform and workflows are on GitHub: [devnomadic/CrowdSecFirewall](https://github.com/devnomadic/CrowdSecFirewall).

## 📋 Changelog

- **2026-12-30:** Initial draft