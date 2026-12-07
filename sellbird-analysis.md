# Sellbird: system analysis

Analysed 2026-12-02 · Repo: https://github.com/ethanplusai/sellbird (v0.5.0, released 2026-11-24, formerly "Harvey")
Local clone: `/Users/ankushjha/Work/sales/sellbird`
Purpose: use it to find clients for Superkreatives in January 2027.

---

## What it is

Sellbird is an open-source (AGPL-3.0), self-hosted Python app for cold outbound. It runs on your own machine and works through a fixed pipeline:

1. **Find companies.** Sources: OpenStreetMap (free), TinyFish (free), DataForSEO (~$0.37 per 1,000 businesses), Serper or Scavio.
2. **Read each company's website for buying signals.** Plain HTTP, no AI calls, no cost.
3. **Find the decision-maker.** It reads the site's team and about pages, at most 2 people per company.
4. **Verify the email.** It learns the company's address pattern, then checks one candidate with Reoon, ZeroBounce or Hunter. Unverified "guess" addresses are never sent to.
5. **Write a personal 3-email sequence.** Claude writes it.
6. **Send** from your own Gmail, Microsoft 365 or SMTP mailbox, inside daily limits and the recipient's office hours.
7. **Handle replies.** It classifies each reply, drafts an answer, honours opt-outs and stops the sequence.

**There is no AI API bill.** Every model call goes through the `claude` CLI on your Claude Pro or Max subscription (or Codex on a ChatGPT plan). It throttles itself to 80% of your daily quota by default.

## Architecture

| Part | File | What it does |
|---|---|---|
| Heartbeat loop | `sellbird/main.py` | Every 15 minutes it checks quiet hours and budget, then makes a **deterministic** choice: `send_campaign > write_campaign > prospect > idle`. No model call is spent on this decision. Replies are read every cycle. |
| Brain | `brain.py`, `claude_runtime.py` | Runs `claude -p` isolated: safe mode, no tools, empty temp folder, none of your CLAUDE.md, hooks or MCP. |
| State | `state.py` (3.6k lines) | SQLite database at `data/sellbird.db`. Each fact is stored as a row in `observations`, so re-checking a company over time builds a history. |
| Signals | `signals.py` | 29 signals. **None are collected until you confirm them.** Cohorts are queries over confirmed signals. |
| Agents | `agents/` | **Scout** (finds and scores prospects), **Writer** (writes the sequences), **Sender** (outbox, pacing, caps), **Handler** (replies, bounces, kill switch), **Analyst** (stats on idle cycles). |
| Send gate | `gate.py` | Plain-code check before every send: unfilled merge tags, banned phrases, length, at most 1 link, undeliverable addresses, do-not-contact list. |
| Dashboard | `dashboard.py` + `web/` | FastAPI app at `127.0.0.1:5555`, protected by a token. Six sections: Today, Outbound, Inbound, People, Calendar, Numbers. |
| Agent link | `mcp_server.py`, `connect.py` | `sellbird connect` adds Sellbird to Claude Code, Claude desktop and Codex as an MCP server. Your agent can read and draft; only you can approve or send. |
| Playbooks | `skills/*.md`, `prompts/*.md` | Plain Markdown that controls how it prospects, writes and handles objections. You can edit these files directly. |

**Safety defaults:** every email waits for your approval in the Outbox until you turn on autopilot. `sellbird sending pause` is a kill switch. All sending stops automatically if the bounce rate goes over 5%.

**Code review:** I found no telemetry and nothing phoning home. Network calls go only to providers you configure.

## Fit for Superkreatives

The signals that matter for a creative, web or marketing agency (confirm what you actually sell):

| Signal | Why it sells agency work |
|---|---|
| `NO_WEBSITE` | Has a business listing and a phone number but no site. The strongest intent signal for selling websites (needs DataForSEO Listings or Maps). |
| `SERP_RANK` 11–30 | On page 2 of Google, so trying and losing. Leads into an SEO or redesign offer (paid, a few cents per search). |
| `RUNNING_GOOGLE_ADS` / `RUNNING_META_ADS` | They have a marketing budget now. Pitch creatives or landing pages. |
| `BLOG_STALE` | Content marketing started and abandoned. Pitch content or social work. |
| `NO_SCHEMA_MARKUP`, `NO_ONLINE_BOOKING` | Concrete, checkable gaps you can name in a first email. |
| `TECH_STACK` | Spots outdated platforms worth a redesign. |
| `INCUMBENT_AGENCY` | Shows who currently does their site. Useful for targeting, but use with care. |
| `FUNDING_ROUND` / `YC_BACKED` | Recently funded startups that need branding and a site (Serper presets). |

**The offer is the most important setting.** Each first email names one finding and offers one free, useful thing that fixes it. For an agency, that could be "a mockup of your homepage with online booking" or "a 5-point audit of your site". Never a discount or a "quick call".

## Setup checklist and timeline for January

**Start the mailbox warmup in December.** A new sending mailbox needs 2–4 weeks of warmup before any cold email goes out.

| When | Step | Cost |
|---|---|---|
| **Now / early Dec** | Buy a **separate sending domain** (never use the main superkreatives domain). Create a Google Workspace mailbox on it. Set up SPF, DKIM and DMARC. | domain + ~$7/month |
| **Early Dec** | Start warmup: TrulyInbox (from $22/month, Sellbird reads its data) or another service | ~$22/month |
| Dec | Sign up for Reoon email verification (600 free checks a month). Optionally add Hunter (25 free domain searches a month). | free |
| Late Dec | Install: `python3.14 -m venv .venv && pip install -e .`. This Mac has Python 3.15 as default. 3.11+ is required; if a dependency won't build on 3.15, use 3.14. | free |
| Late Dec | `sellbird train https://<superkreatives site>`, work out the offer, then `sellbird signals --confirm free` | free |
| Late Dec | Choose the target ICP: industries, cities or countries, decision-maker titles | free |
| **Jan** | `sellbird discover` (start free, then DataForSEO from a $50 deposit). Approve drafts by hand for the first batches. Ramp from 5/day up to the daily cap. | |

## Things to watch

- **Compliance depends on who you target.** US prospects: CAN-SPAM requires a postal address in every cold email (`compliance.postal_address`). UK/EU prospects: PECR and GDPR are stricter, and UK sole traders need consent. Sellbird's optional Precleared check only supports 14 sender countries, and **India isn't one of them**.
- **Leave LinkedIn automation off.** It breaks LinkedIn's terms and can get the account banned.
- **OpenStreetMap coverage is thin** for businesses without a storefront. Plan on DataForSEO for real volume.
- **It uses your Claude subscription quota.** The 80% cap leaves headroom, but heavy runs compete with your own Claude work.
- **It's pre-1.0 and moves fast** (0.5.0 shipped a week before this analysis). Run `git pull` before starting in January.
- **AGPL licence:** fine for internal use. It only matters if you modify Sellbird and offer it as a service to others.

## Key commands

```
sellbird train <url>        # learn the product
sellbird signals --confirm free
sellbird discover --estimate / --providers / --provider dataforseo_listings --max-spend 2
sellbird dashboard          # private link to 127.0.0.1:5555
sellbird run                # start the loop
sellbird outbox             # review and approve drafts
sellbird warmup             # is the mailbox ready?
sellbird export             # CSV of verified prospects only
sellbird sending pause      # kill switch
```
