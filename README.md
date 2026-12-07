# Superkreatives sales outreach

Everything for winning new Canadian mortgage-broker clients: the outreach bot, the prospect list and the plan.

> **Private repository.** It holds real people's names, email addresses and phone numbers. Don't make it public or share the CSV files outside the team.

## Status (December 2026)

| Item | State |
|---|---|
| Prospect research | 72 brokers listed, 63 with an email address |
| Sellbird analysis | Done |
| Sellbird installed, configured or trained | **Not yet** |
| Sending domain and mailbox warmup | **Not recorded as started** |
| Emails sent | **None** |
| Outreach start | Planned for January 2027 |

## What's here

| Path | Contents |
|---|---|
| [`sellbird/`](sellbird/) | The bot: a copy of [Sellbird](https://github.com/ethanplusai/sellbird) v0.5.0 (upstream commit `8c743f1`), unmodified |
| [`prospects/mortgage-brokers-canada.csv`](prospects/mortgage-brokers-canada.csv) | The combined, scored prospect list |
| [`prospects/raw/`](prospects/raw/) | Research by region, before merging |
| [`sellbird-analysis.md`](sellbird-analysis.md) | How Sellbird works, how it fits us, costs, risks and the January timeline |

Sellbird is open-source software written by its own authors, not by Superkreatives. It is licensed AGPL-3.0; see [`sellbird/LICENSE`](sellbird/LICENSE) and [`sellbird/NOTICE`](sellbird/NOTICE).

## How the bot works

1. Finds companies that fit.
2. Reads each website for reasons to buy.
3. Finds the person who decides.
4. Verifies the email address.
5. Writes a personal three-email sequence with Claude.
6. Sends from your mailbox, within daily limits.
7. Reads and sorts replies, and honours opt-outs.

By default every email waits for your approval. Model calls run on your Claude or ChatGPT plan. The mailbox, warmup and some data providers cost extra. Architecture details are in [`sellbird-analysis.md`](sellbird-analysis.md), and full product documentation is in [`sellbird/README.md`](sellbird/README.md).

## The prospect list

Collected on 2026-12-02.

| Region | Brokers |
|---|---|
| Ottawa / Eastern Ontario | 19 |
| Alberta | 18 |
| Greater Toronto Area | 18 |
| British Columbia | 17 |
| **Total** | **72** |

Quebec was left out because it needs outreach in French.

Useful columns:

| Column | Meaning |
|---|---|
| `fit_score` | 3 to 5, higher is a better prospect (25 brokers score 5, 36 score 4, 11 score 3) |
| `emailable` | `yes`, or phone and social only |
| `email_source_url` | The page where the address was found |
| `site_type` | Own site, franchise profile page, or none |
| `gaps_summary` | What is weak about their web presence |
| `best_pitch` | Suggested service and opening angle |
| `status` | All `new`; update it as you work the list |

Websites change, so recheck a broker's site before quoting a gap to them.

## Rules before sending anything

- **Follow CASL.** We rely on implied consent only for addresses a broker publishes. Check `email_source_url`, and confirm the page has no "no unsolicited email" notice and the message relates to their business role.
- **Identify the sender and offer an unsubscribe** in every email, with a mailing address. Set `compliance.postal_address` in the Sellbird configuration.
- **Never email existing clients.** Known so far: Honest Mortgage and Scott Bourke (yourbestmortgage.ca). The full client list still needs to be checked against the prospects. A "developed by SuperKreatives" footer also marks a client.
- **Use a separate sending domain**, not the main Superkreatives one, with SPF, DKIM and DMARC set up.
- **Warm the mailbox for 2 to 4 weeks** before the first cold email.

## Setup

Needs Python 3.11 or newer and a signed-in `claude` CLI.

```bash
cd sellbird
python3.14 -m venv .venv
source .venv/bin/activate
pip install -e .
cp .env.example .env            # add your keys; never commit this file

sellbird train https://superkreatives.ca
sellbird signals --confirm free
sellbird dashboard              # private page at 127.0.0.1:5555
```

### Load the prospect list

Sellbird's importer does not recognise the columns `broker_name` and `brokerage_name`. Make a copy with them renamed to `name` and `company`, then do a dry run:

```bash
sed '1s/"broker_name"/"name"/; 1s/"brokerage_name"/"company"/' \
  ../prospects/mortgage-brokers-canada.csv > /tmp/brokers-import.csv

sellbird import /tmp/brokers-import.csv --dry-run
sellbird import /tmp/brokers-import.csv
```

Importing emails nobody. Addresses are checked as they come in, so set up an email verifier (such as Reoon) first; unverified guesses are never sent to. Remove existing clients before importing.

### Day to day

```bash
sellbird warmup          # is the mailbox ready?
sellbird run             # start the loop
sellbird outbox          # review and approve drafts
sellbird sending pause   # stop all sending
```

## Updating Sellbird

The project changes quickly. `sellbird/` here is a plain copy, so before installing in January, replace it with the latest upstream release and update the version noted above.
