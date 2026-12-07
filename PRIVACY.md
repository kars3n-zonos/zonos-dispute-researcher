# Privacy policy: Zonos Dispute Researcher (Tools)

This is a Tampermonkey script for Zonos brokerage staff, on brokerage.dashboard.zonos.com. This note explains what it reads, where that goes, and what is kept.

It has no ads and no analytics. It never sells data, and it uses data only for the features described here. **No keys are built in.** Everything optional below stays off until you set it up under Settings.

## What it reads

- **The portal pages you open, and the portal's own data.** It uses your existing sign-in, the same way the portal does: the work queue, orders, disputes, questionnaire sessions, screening details, and company names.
- **A merchant's website**, when you research a dispute: the one saved for that merchant, the portal's Website field, or a guess from the email domain. It fetches public pages and never sends your cookies.
- **claude.ai**, only in the tab that **Open in claude.ai** opens. It fills the message box there, and keeps Claude's finished answer on your computer until the dispute's page saves it.
- **Your Claude Code research sessions**, on claude.ai, only the ones this script started for you (Research in Claude Code). Once a session finishes, its final message (the answer) is read with your claude.ai sign-in in this browser, from the dispute's page or from the session's own tab.

## Where data goes

- **The portal itself.** Classify, Analytics, the Portal+ queue and its bulk actions call the portal's own API, in the mode the portal is in. Bulk actions change orders only after you confirm them. Claude's answers (from Claude Code or claude.ai) are added to the dispute's Notes through the portal's own notes API, and the team's Notes are read into the research prompt.
- **claude.ai**, only when you click Open in claude.ai: the research prompt and the documents you leave ticked. They go into your own chat and are not sent until you press Enter.
- **Entry Assistant** (entry.kars3n.com):
  - HS codes and countries of origin, for the HTS facts in research prompts. This uses your own token and only happens once you save one.
  - In the Entry Assistant window, the codes being looked up.
- **Claude Code (api.anthropic.com)**, only if you set up a cloud routine. To start your routine it sends the research request: the research prompt (the case's details from the portal, the disputed lines and claims, the team's Notes) and links to the order's documents.
- **No Google Sheet or Google Docs** (since 8.2.0). Nothing is sent to Google.
- **A notes server**, only if you enter its address. It sends saved answers, with your name, to share them with coworkers who use the same server. To join, it sends your dashboard sign-in token once; the server checks it and keeps your name and zonos.com email.
- **Official screening lists.** "Listed on" links open the list's own site in a new tab. Nothing is sent to them except that the page opens.

Nothing else leaves your browser.

## What is kept on your computer

Tampermonkey's storage for this script keeps:
- **Your settings and keys.** These are never shown again once saved. Copy my setup puts them on your clipboard only when you click it.
- **Window and queue preferences:** the Entry Assistant window's place and size, saved views.
- **Research records and answers.** For each dispute, the latest saved answer and when each line was sent to Claude, and its Claude Code research requests (when, the session link and the answer).
- **Company names** the portal returns, cached to load the queue faster.

Removing the script from Tampermonkey removes all of it.

## Contact

Questions or requests: open an issue at https://github.com/kars3n-zonos/zonos-dispute-researcher/issues, or contact the maintainer.
