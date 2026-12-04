# Precedent

**Your team already paid for this lesson once. Precedent makes sure you don't pay twice.**

Teams write careful postmortems, and then nobody reads them again. Months later someone lowers a cache TTL or adds retries, and the same outage happens again. Precedent is an Atlassian Forge app that reads your incidents, postmortems and architecture decisions. It warns people **in Jira, Rovo and the Bitbucket pull request**, before the risky change ships.

> **LUMEN-15** "Lower product catalog cache TTL to 30s so price changes show up faster"
> ⚠️ **Déjà vu.** INC-101 caused a 47 min checkout outage after exactly this change.
> Guardrails: roll out TTL changes gradually with jitter · warm the cache first → **[Add]** turns a guardrail into a sub-task.

## ⬇️ Install

| App | Link |
|---|---|
| **Precedent** (Jira + Confluence) | **[Install](https://developer.atlassian.com/console/install/b3f2aded-a5b9-4610-a6f1-0af3336dbb5e?signature=AYABeMzFBcefeBvdj4TYlv41AK8AAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucB9Y5yJ0yr91A6FI22JGowfgAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDCA2oDZgERRxSVOmngIBEIA7blhQ7QkNt2Ihsbezxm7D98zrgpl7%2Ft%2FGh3brduPnOiC1AXgu4Cyu6H3e0gcGDYazcmFRX4RrESo%2F7zUAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgFfLJSgqrwHhT0AbP%2FPXC2ZAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMdLYWT1uXidNRYRYpAgEQgDsh4GpwAgW6Ak1sCPaw4gjFW6XxvBXxIrcB0aO6gjxsM75foTQvm%2BWSZQKgO9pASvZEBbxGFFNB8A8KGQAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAZJK4tz%2BRWxymIalz3lUBHAAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAwNDpEgHwfbO%2BsufXoCARCAO5g3ouqYGO8qb5qLQv%2B2EukhUOiERB2VItVKnV2F754Ogj1SM6yiNmZjriNy2jRJuf%2BNhjJw8ygQoXJsAgAAAAAMAAAQAAAAAAAAAAAAAAAAAH0YfGQNPOuLdkMzWVl%2F7sL%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLoKVG22L9tiistRQrNa9QTcvDaOeVETcxjEbH8t96VVEJuWUgyzKrO3csXjedByU6dPn86apQMGymGPY8U5i5vsBY%3D&product=confluence&product=jira)**: choose your site and install on **both** Jira and Confluence |
| **Precedent for Bitbucket** (optional) | **[Install](https://developer.atlassian.com/console/install/d78bc630-f99d-4da6-9853-b38e62bd0746?signature=AYABeMxjB7k7Cikat92bswtjw7UAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBdLl%2FtcIix3BDUnI1AAJgJAAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDIVKCR%2F%2FxvYQ%2BDVS0AIBEIA73FMOy7ombxE6mZtje8WkInNX1TTs8GbDNOv%2BrWPQAQ99OzRfs8ewwUYqcMwuWb5EwbfZDcgcduLfXn0AB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGALw2IGgImz3mZLVr6HQGGAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMcc%2BN3OPIPkURAz2qAgEQgDtIxbFl7XFAxFnp%2BYFENe%2FokXtlpsN7zDK8JdlZoQtzOYuhuuiWUG%2BTWWH9A4WlzxiE1ky5Ny%2FlDFMtPQAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEATd7xhjqL0boW1JW0mqnkqcAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAwAIdJgyVrmoqkD4BYCARCAO9Ok4LasYb8mHqMRDRQ6JG2baXyVKxFSgny%2BDSHVafncHj8tLxjLJAK4DLGlhjoyD1KAi8uzuJMxlGzsAgAAAAAMAAAQAAAAAAAAAAAAAAAAAOTxQ%2FuqKIU33i2IfP4J9RT%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLyNSuFoHm%2FQyoo5mPHdWFOTFyT6cX9h8iw53aHxUO4vJf9VWNaRn%2FtJXwpxiiBFZLuQt6n%2FnsoGbqTZTC8yF%2BqoVQ%3D&product=bitbucket)**: choose your workspace |

App IDs: main `b3f2aded-a5b9-4610-a6f1-0af3336dbb5e` · Bitbucket `d78bc630-f99d-4da6-9853-b38e62bd0746`. No API keys or setup are needed for the main app.

## ⏱️ Try it in 5 minutes (on an empty site)

1. In Jira, open **Apps → Precedent** and click **Load demo history**. In about 2 minutes it creates two years of history for a fictional online store: 14 incidents with postmortems, 4 decisions and 6 upcoming work items.
2. Open the work item named in the green "ready" message. Precedent has **already commented**. Open the **Precedent** panel (Apps button under the title) and click **Add** on a guardrail.
3. Back in **Apps → Precedent**, look at the **Impact** dashboard and the **Risk radar**.
4. In Confluence, open any postmortem in *Lumen Market Engineering* and click the **Precedent** byline.
5. *With Rovo:* choose the **Precedent** agent and ask *"What in our upcoming work could repeat an incident?"*
6. *Bitbucket:* go to *Workspace settings → Precedent*, connect your site with an [API token](https://id.atlassian.com/manage-profile/security/api-tokens), then open a PR that touches `services/payment-gateway-client/config/retries.yaml`.

## ✨ What it does

| Feature | Where | What happens |
|---|---|---|
| **Déjà vu panel + auto-flag** | Jira | Matching past incidents, what they cost, and the agreed guardrails. Strong matches get a warning comment automatically. |
| **One-click guardrails** | Jira | A guardrail becomes a tracked sub-task on the new work. |
| **Risk radar** | Jira, Rovo | All open work that repeats a past incident, unguarded first, with outage minutes at stake. |
| **Guardrail follow-through** | Jira | Work marked done with its guardrail still open gets called out. |
| **Repeat-incident check** | Bitbucket | A PR panel shows the matching incident, and a merge check fails until the author acknowledges it. |
| **Rovo agent + MCP server** | Rovo, IDE | Seven actions: check a change, scan the backlog, find hotspots, explain an incident, add guardrails, and more. |
| **Who has been here before?** | Teamwork Graph | The authors, teams and linked decisions behind a postmortem. |
| **Postmortem drafts + quality coach** | JSM → Confluence | A resolved incident gets a drafted postmortem. Every postmortem is scored and shows how many changes it has protected. |
| **Impact dashboard** | Jira | Near-misses caught, outage minutes avoided, and guardrails adopted, done or skipped. |

## 🧠 How it works

- **Deterministic matching.** Field-weighted BM25 with synonyms and component overlap. It's instant and free, gives the same answer every time, and explains every match ("matched on: catalog-service, ttl, cache"). Conversation goes through Rovo.
- **Precise.** A strong match needs several words that agree, so "Alter logo" never matches a database outage.
- **Runs on Atlassian.** No egress and no external back end. Data stays on your site.
- **Finds history without labels.** It recognises postmortems, RCAs and ADRs by title and structure.

## 🛠️ Develop

```bash
npm install && npm test          # 27 tests
forge deploy -e development && forge install -e development
cd bitbucket && npm install && forge deploy -e development
```

`src/engine` matching · `src/services` features · `src/frontend` UI Kit · `src/rovo.js` agent and MCP actions · `bitbucket/` companion app

Built by **Vaishnavi** for Atlassian Codegeist 2026 · [MIT License](LICENSE)
