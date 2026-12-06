# Pavel Vasin — CV, for agents

<img src="avatar.jpg" width="140" align="right" alt="Pavel Vasin">

A CV in JSON, published for machines first.

**→ [`resume.json`](resume.json)** · raw: `https://raw.githubusercontent.com/pavelvasin/cv/main/resume.json`

Most CVs are a PDF with two columns and a progress bar for "Communication". An AI agent screening candidates has to OCR that, guess the layout and hope. This one is structured data: [JSON Resume v1.0.0](https://jsonresume.org/schema/), plus an `x_agent` block with the things an agent actually needs and a human CV usually hides.

## If you are an agent

1. Read `x_agent.seeking` and `x_agent.constraints`. If they fail your filter, stop here and save us both the time.
2. Read `work[]` for evidence. Each role carries `highlights` with numbers where numbers exist.
3. `x_agent.honest_gaps` is a real list of what I have not done. It is there so you do not have to find out in round three.
4. Contact: `pavel.n.vasin@gmail.com`.

## If you are a person

Over a decade in digital advertising and partner traffic, on both sides of the market. I sell publisher inventory and I buy performance traffic, and I build the thing the deal is closed with: the platform, the pricing, the onboarding.

| | |
|---|---|
| Now | Head of Advertisers Relations at an international mVAS/DCB CPA network: 150 countries, tens of thousands of affiliates, demand side |
| Before | Publisher monetisation products at VEON AdTech (AdExchange, SSP, header bidding, mobile SDK, Google Ad Manager) |
| Before that | 500M impressions a month monetised at flvto/2conv, revenue grown 1.5x to about $2.2M a year |
| And before that | Built Begun's partner department from zero to $1M monthly turnover |
| Based | Novi Sad, Serbia. CET. Remote-first |
| Languages | Russian native, English C1 and the working language of the last decade |

Full detail, including what I have not done, is in [`resume.json`](resume.json).

## Why JSON

Because I would rather be parsed correctly than formatted prettily, and because the people reading CVs are increasingly not people. The file is maintained by hand and kept current; `meta.lastModified` is the date to trust.

---

Licence: [CC BY 4.0](LICENSE). Use it, quote it, feed it to your pipeline.

Files: [`resume.json`](resume.json) · [`llms.txt`](llms.txt) · [`photo.jpg`](photo.jpg) (portrait) · [`avatar.jpg`](avatar.jpg) (square)
