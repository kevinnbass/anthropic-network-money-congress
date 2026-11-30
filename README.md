# Anthropic's network and Congress: the record, 29 figures, and the code that draws them

This repository holds a record of documented connections between Anthropic's network (Anthropic, its funders and the funders of the AI-safety field, the organisations they fund that work with Congress, and their officers, PACs and lobbyists) and the members of the 119th Congress: 135,720 rows in 15 tables (14 source tables, each row with its source, and a member table built from them). Members are counted as the 533 serving on November 26, 2026; two seats were vacant (`research/roster_serving.csv`). It also holds the 29 figures drawn from that record and the scripts that draw them, so anyone can rebuild every figure from the tables here.

**A connection is a documented record, not an allegation of influence.** A contribution is not a vote, and an independent expenditure is not coordination. No motive is asserted anywhere.

**Read it as a story:** [454 of 533](https://kevinnbass.github.io/anthropic-network-money-congress/), the record told in 5 slides, with four chapters that go deeper (6 more slides) and four other ways to read it (seven questions answered from the record; look up your member; the decade, year by year; a thread of cards for X), laid out for a desk and for a phone. On every page, the marks that stand for records (a seat, a bar, an amount) open those records in a side panel: date, who, to whom, amount, for or against, the source's own words and a link to the source, and a link that reopens the page with that panel open. It is a draft. Audit X92 checked the main story and chapters against an expanded list that includes every drawing. Audit X94 checked the other pages and left names inside quoted filings without an individual public-role check. The cover, the slide on the bigger money and five of the six chapter slides were then revised on what two readers said (round 17, November 28), and the questions page's first slide, which reuses the cover's drawing, changed with it; its audit (X95) found eight things that are not yet corrected: see the open list below. Every number on it is computed from the tables here, and each slide lists the rows behind it ([`docs/rows.json`](docs/rows.json)). [See the release history](HISTORY.md).

![454 of Congress's 533 members have a documented connection to Anthropic's network](figures/congress-01-connection-grid.jpg)

## Status: updated November 30, 2026; the final check's corrections applied, with the limits it stated

For serving members, against the version published here before:

| Kind of connection | Before (535 first seated) | Now (533 serving; Nov. 28) |
|---|---|---|
| Individuals' contributions | 202 members, $5.2M | 240 members, $9.2M |
| PAC contributions | 118 members, $328K | 190 members, $640K |
| Outside spending by committees with a network receipt (from their first network receipt) | 201 members, $525M | 184 members, $490M |
| Lobbyists' own contributions | 293 members, $1.2M | 356 members, $1.8M |
| Lobbying reports naming a bill the member sponsored | 8 members | 38 members |
| Any counted connection | 435 of 535 | 454 of 533 |

- **Repeated filings.** Some transactions appeared in both a notice and a regular report, in a filing and its amendment, or in both the giver's and recipient's reports. Each is counted once now.
- **Records that were not statements.** The statements table included witness and signatory lists, citations, reprints and duplicate entries. They are no longer counted. The audit also corrected the speaker, date, venue or excerpt where the document disagreed with the table.
- **Wrong speaker.** The audit found a Congressional Record quotation attributed to the wrong member. The statement counts only under the member who spoke it.
- **Missing member.** Some counted PAC gifts lacked the member's name. The receiving committees' registrations supplied the links.
- **Not a move.** Two commissioners were counted as moving from the network into a congressional body; Anthropic's own announcement shows both already served when it named them to an advisory council. Figure 05 counts 26 people in that direction, all fellows.
- **Restated lines.** Conduit or memo copies of counted gifts, refunds, repeated outside-spending lines and timeline method notes are held for reference.
- **Gifts restored to the count.** The same rule was tested on memo and conduit entries held for reference. Gifts passed through ActBlue were restored where the record held no receipt on the candidates' own reports. Neither candidate serves in Congress.
- **Lobbyists' gifts held out of the count.** The audit read the filed returns for held gifts that named a serving member and a person as the giver and fell in the counting window. Duplicate records and entries replaced or withdrawn by amendments stayed held for reference. The count uses the current return and names the member when the filing supplies the link. Each gift is still counted once.
- **One rule for committee receipts.** The figures on committee receipts and on where outside money went now both include qualifying receipts from the contributions table.
- **Captions and lists.** Captions that left out a condition the code applies were completed, and so were lists of cited rows that left out rows a figure counts.
- Outside spending now counts only from the day a committee received its first network gift on record. The figure table in `FIGURES.md` gives the current numbers.

**Not finished. Until these are done this update is not called verified:**

- Audit X86 closed with filing, identity, affiliation or date evidence still needed. The three evidence rows that were still listed without a completed check (the Center for AI Policy's entry, an adviser's entry and a former official's entry) were audited on November 28 as they now stand; see below.
- Five pairs of counted rows share a member, a date and a whole-dollar amount. Their filings still leave open whether each pair is one transaction or two ($27,399 of outside spending, $5,400 of contributions, $3,500 of lobbyists' gifts). Both rows of each pair are counted.
- The final check (X68) left seven verdict rows and a companion-study calculation unrecomputed. It could read only part of the sample for a counting rule, and some dated cells needed unavailable images.
- Audit X94 left names inside quoted filings without an individual public-role check.
- The story's audit has reported and every finding has a written answer. It read the story published on November 28 element by element against the tables: 3,163 checks, 7 distinct errors and 30 qualifications. Two were faults in the record itself and are corrected in the tables (the two items on a legal first name and a double-counted expenditure, below). The rest were in the story's sums and wording and are corrected there: three sums of same-race spending had left out lines with no candidate id ($857K, $1.1M and $472K; they read $854K, $961K and $428K); one amount was rounded differently from figure 29; a label called five event records trips; and a sentence said a fellowship's host directs the fellow's work, which no saved page says. One finding was withdrawn after a second read: the audit said one lobbyist's gift ($1,000) belonged under the stricter of the two lobbyist counts. Under that count's written rule a lobbyist is counted until 90 days after the last quarterly report that lists the lobbyist for the client; the firm's reports list this one for the four quarters of 2024 only and the gift is dated March 30, 2026, so the table was right. The rule was rerun over all 518 gifts of that class and none moves. A review then recounted all 518 with its own code and agrees on every one. Still open from the audit: the count leaves out 560 memo and conduit lines of gifts (the story now says so), which could raise the cover's 454 to at most 458. The story itself: the cover's seats with no record are now its quietest mark and its key adds up in one line. A new last slide, which tightens the cover's count step by step from 454 members with any record to 201 with a gift from Anthropic's own employees or its PAC, was built three times and read by six readers who had not seen the story. They found it clear and not an ending, so by the rule fixed before they read, it is not published; neither is a redrawn outside-money slide, whose example they could not interpret. Both go into the next round. The audit and the readers were Claude Opus runs, because the engine that usually runs them was at its usage limit.
- The story changed on November 30 after a round of six readers who had not built it (round 20; the account is in the [release history](HISTORY.md)). Its last slide is now about the people who moved between congressional offices and the network; the lobbying slide says what the named bills are; two chapter slides were redrawn. A new cover and a new outside-money slide failed the readers' rule and were not installed. The changed slides have not been audited yet: an independent audit of this build starts with this release, and the series stays marked a draft.
- Audit X93's remaining work covers numbers in the verdict table that lack a sentence-level source and older claims for which it could not recover the dated record. Those claims are in the [release history](HISTORY.md), each marked where it was not re-derived.
- Conduit gifts (gifts passed through a processor such as ActBlue): two reviews read the corrected forms line by line and confirmed 1,687 of 1,715 cells and 263 of 282 role changes. The confirmed lines on rows whose destination is complete are applied (1,418 cells on 676 rows; 222 conduit copies set to context, 41 restored to evidence). No member's count changed. Figure 14's count of direct contribution records fell from 4,375 to 4,209 (4,203 since the held rows' review, below): 166 small gifts ($9,024.79 in all) are the processor's record of an earmarked gift with no receipt of the recipient's on file, are now labelled as conduit records, and wait on the author's decision on how such receipts count. On the roster (figure 22) the Schmidts' line fell from 1,722 rows to 1,560 (1,558 since the held rows' review). Held for a rebuild that treats each row's destination as a whole: 134 cells, 19 role changes and 131 corrections the forms had left out, on 108 rows.
- A sweep read all 135,731 quotation cells and found 1,802 counted rows whose quotation holds a saved page's markup, its header or a cut-off tag instead of the page's words; 1,462 of them are grant rows. Corrected quotations for 1,783 are applied, each confirmed by a review. Of the other 19, 11 are among the ledger lines that are no longer counted as grants (two items below). 8 counted rows are not yet corrected: 3 corrections were refused by their review (one passage omits a bill number, one row's recipient cell disagrees with the page, one registry line is cited by two rows); for 4 the review overruled a hold and the correction is still to be written; and for 1 the saved page is another organisation's. A check refuses any other counted row with markup in its quotation.
- The review of those corrections read 60 counted rows the sweep had not flagged: 12 hold a quotation rebuilt from a filing's data fields, with field names changed or added, instead of the filing's own text, and one ends in a cut-off address. A census of every counted quotation against its saved source followed (40,995 rows): 15,860 are a passage of the saved text as it stands; 16,674 are a passage that stops inside a word or value, nearly all at the cell's 300-character limit; 7,791 give a filing record's own fields in another order than the file's; 670 are not in a saved copy that can be read (374 not found, 251 with no readable saved copy, 24 a collector's own summary, 21 two passages joined). Corrections were drafted for the cut and reordered rows and are not applied: a cut cell is the source's own text and a reordered one holds the record's own values, while the drafted passages would drop the recipient's name from 22,403 rows. So for a record saved as data, a quotation cell holds the record's own fields, possibly reordered and ended at 300 characters. Open as defects: the 670 rows, and 272 rows whose amount or date is not printed in the record the quotation comes from. Neither class has been read row by row yet.
- Grant rows. Every row of the grants table has been classed by what its source entry is, and the classing reviewed. Seventeen lines of a donor's ledger are no longer counted as grants: 11 are returns of grant funding by the recipient, 6 are payments for costs or services. On the figures this moved three yearly bars: in figure 21, grants to other causes read $3.9M for 2018 (it was $4.2M) and $76.6M for 2024 (it was $76.7M); in figure 14, the 2018 bar of grants to other causes reads $5.6M (it was $5.9M). Figure 21's totals and every member count are unchanged. An earlier note here said the change would move no published rounded total; that was wrong for these three bars. Still counted, and not decided: 313 rows ($93.3M) are recommendations of a grant-recommendation process with no payment record on file, and that process's own page says a recommendation may not be finalised as a grant; without them figure 21's $931M would be $867M. Until the author rules, read that total as awarded, paid or recommended, not as paid. With the returns set aside, the grants they answer are counted at their full amount: $542,836 came back to the donor's vehicles, and three grants ($414,500) were returned in full. The review also found, among rows left counted: 38 recommendations that may repeat a payment also counted from the donor's own ledger (9 of 10 sampled probably do); 34 rows ($6.1M) of 2015 that a donor-advised fund paid on the Future of Life Institute's advice, 14 of them naming a project where the recipient belongs; and 4 rows ($3.7M) of a donor's undisclosed donations with no recipient.
- State gifts. California's registry can be read from the donor's own filings and from what it lists as received from that donor; the project had collected both sides and compared each only with itself. Eleven rows held, from the donor's filing, a gift the recipient-side listing also holds; a review read both records of each and confirmed that each pair is one transaction, and the eleven are no longer counted. Counted state gifts fell from $71.8M to $56.4M: in figure 20 Cari Tuna reads $15.4M (it read $29.9M) and Dustin Moskovitz $750K (it read $1.5M); figure 14's state bars read $16.8M for 2018, $7.1M for 2020 and $17.8M for 2022 (they read $21.6M, $7.4M and $28.0M). No member's count changed. A second review then read twelve more rows that repeat a gift ($912,900), each on both saved records (the donor's own line and the recipient's own receipt), and they were set aside on November 30. The largest is Anthropic PBC's own $850,000 gift to the California Democratic Party of Aug. 5, 2026, which the party reports as two receipts; it had been counted as $1.7M. Counted state gifts are now $55.5M (921 rows): in figure 20 Anthropic PBC reads $1.4M (it read $2.2M), Mike Krieger $251K (it read $299K) and the California Democratic Party $1.3M (it read $2.1M); figure 14's state bar for 2026 reads $11.1M (it read $12.0M). Again no member's count changed. Seven other look-alike pairs are two gifts each (two transaction numbers, or a primary and a general election line) and stay counted; an eighth pair, one donor's $19,600 twice on consecutive days, was read on the recipient's own filing and is two gifts as well. Not yet in the record: fourteen second gifts ($134,700) that have no row; they wait on the author's decision about the processor's lines. Recipient ids: 428 counted California rows now carry the state's id of the committee that received the gift, every one confirmed by a review (for 208 of them the donor's form prints no id, and the recipient's own receipt was found a second time, independently, in the state's bulk export). Of the 454 rows the first forms had held, a second forms lane matched 274 to the recipients' own receipts in the project's data lake; a review found each receipt again with its own queries, confirmed all 274, and they were applied on November 30, so 691 of the 871 counted California gifts now carry the recipient's id. The other 180 could not be matched under the first rule: for seven the review found the receipt after all, filed under a misspelling of the donor's name (they need a form and a second read); for 65 only other committees book a receipt of that amount, 32 are dated after the lake's copy of the export, and the rest are booked on other dates or in other splits, are refunds, or have no receipt in the state's export at all (several are committees that file locally). They go back for forms under wider, stated rules. Rows naming ActBlue California as recipient ($466,015) are a processor's lines; how such lines count is with the author, with the conduit question below.
- Conduit gifts, the 108 held rows: each row's destination was rebuilt as a whole and a review read every line. Applied: 153 cells on 52 rows, which now name the recipient committee as registered on the day of the gift, and 8 rows set to context (four name a different filer from the person they had been matched to; four are a processor's copy of a gift the recipient's own lines already count). No member's count changed. A second set of forms, for the rows the reviews sent back, was reviewed line by line (155 lines; every cell correction and status change confirmed) and applied on November 30: 113 cells on 52 records. On 34 gift records a processor's line now names the committee the gift was earmarked for; eleven grant records name the institution paid where they named a project; seven quotations were replaced by a passage of the record's own saved page. Three processor copies of gifts ($5,410) are set aside, and three small gifts by Anthropic employees to committees that are not a member's ($1,510.12 together) are restored as records of who gave; they add to no member's count and to no dollar total. No member's count changed. Figure 7's yearly record counts move by one or two (2017 reads 183, 2018 reads 2,418, 2024 reads 6,708, 2026 reads 7,693), figure 14 counts 4,202 records of direct contributions (it counted 4,203), figure 21 ranks 269 grantees (it ranked 275) and figure 22 lists one record fewer for Eric Schmidt and for Dario Amodei. Still waiting from these forms: 12 records, where the review found that a held line can be settled from the 2026 filings, that the forms left a correction out, or that the question is the author's.
- Gifts filed under a legal first name. Figure 3 matches a giver to the roster by name. Three people on the roster file gifts under a legal first name (Thomas for Tom Brown, Michel for Mike Krieger, Christopher for Chris Liddell), each with Anthropic as employer, and eleven such gifts ($40,000) to serving members were not drawn. The roster now records those names: figure 3 draws 480 gifts from 23 donors; its 2024 total reads $805K (it read $800K), its 2026 total $914K (it read $879K) and Tom Brown's bar $103K (it read $75K). The check was run over all 61 people on that roster and found these three. A script now fails when a counted gift carries a roster surname under a first name nobody has decided on.
- One expenditure counted twice. A committee's report and a later filing both list the same $125.26 expenditure for Greg Casar, and both lines were counted. One is now set aside. Of 23,139 counted outside-spending lines it was the only one marked as a copy of another. No member's count changed.
- One client, one label. A 2023 lobbying registration and its amendment name their client Open Philanthropy; every later report under the same registration names Open Philanthropy Action Fund. Once the two records carried the name as filed, figure 4 would have drawn one registration as two clients. The figures now label every filing of a registration with the name most of its filings print, and a script fails if a registration is drawn under two labels. Of the 90 registrations in the record this is the only one whose filings print two names.
- The author has yet to decide how to count conduit receipts, whether a documented advisory council appointment qualifies when payment is undisclosed, and whether a grant recommendation with no payment record counts as a grant.

Corrections that come out of those checks are pushed here as they are applied. [`FIGURES.md`](FIGURES.md) gives each figure's reading and limits. A script checks the numbers in the verdict table from which these readings are exported. The audits read the wording.

## What is here

| Path | What it is |
|---|---|
| [`figures/`](figures) | The 29 figures, each as `.html` (the page itself), `.png` and `.jpg`. |
| [`FIGURES.md`](FIGURES.md) | For each figure: what it shows, and what cuts against that reading. |
| [`research/`](research) | The record: 15 tables and the helper tables the figures read. [`research/README.md`](research/README.md) explains the files, the columns and what was changed for this public copy. |
| [`case.json`](case.json) | Which rows count: each row's role (evidence, context or negative). The same roles are in `research/row_roles.csv`. |
| [`scripts/`](scripts), [`lib/`](lib) | The scripts that build the member table and draw the figures, and the small drawing library they use. |
| [`docs/`](docs) | The story series: one page of 5 slides (`index.html`, with its fonts) and four chapter pages (`deep1/` to `deep4/`, 6 slides), each with the words of each slide (`slides.json`), the rows behind each slide (`rows.json`), the rows behind each mark (`marks.json`) and the records the side panel shows (`records/`); and the four other ways to read it (`questions/`, `member/`, `decade/`, `thread/`, the last with its cards for X). GitHub Pages serves it at the address above. A draft. |
| [`figures-alt/`](figures-alt) | Three alternate views, drawn by the same code from the same rows. See "Alternate views" below for their status. |
| [`SCRUB-LOG.csv`](SCRUB-LOG.csv) | A count of the cells changed for this public copy: API keys and local file paths, nothing else. |
| `network-money-per-member.*`, [`data/`](data) | The chart of direct money per member and the rows it draws. See "Direct money per member" below. |

## The figures

Titles are as printed on each figure. [`FIGURES.md`](FIGURES.md) gives the full reading of each one and its limits.

| # | Title | Files |
|---|---|---|
| 01 | 454 of Congress's 533 members have a documented connection to Anthropic's network | [jpg](figures/congress-01-connection-grid.jpg) · [png](figures/congress-01-connection-grid.png) · [html](figures/congress-01-connection-grid.html) |
| 02 | Public First family money in and out, by race | [jpg](figures/congress-02-public-first-family-by-race.jpg) · [png](figures/congress-02-public-first-family-by-race.png) · [html](figures/congress-02-public-first-family-by-race.html) |
| 03 | Principals' hard money to sitting members | [jpg](figures/congress-03-principals-hard-money-by-party-and-cycle.jpg) · [png](figures/congress-03-principals-hard-money-by-party-and-cycle.png) · [html](figures/congress-03-principals-hard-money-by-party-and-cycle.html) |
| 04 | Lobbying spend and the lobbyists' Hill origins | [jpg](figures/congress-04-lobbying-spend-and-hill-origins.jpg) · [png](figures/congress-04-lobbying-spend-and-hill-origins.png) · [html](figures/congress-04-lobbying-spend-and-hill-origins.html) |
| 05 | The revolving door, both directions | [jpg](figures/congress-05-revolving-door-both-directions.jpg) · [png](figures/congress-05-revolving-door-both-directions.png) · [html](figures/congress-05-revolving-door-both-directions.html) |
| 06 | Federal money to the network | [jpg](figures/congress-06-federal-money-to-the-network.jpg) · [png](figures/congress-06-federal-money-to-the-network.png) · [html](figures/congress-06-federal-money-to-the-network.html) |
| 07 | Election years spike with outside spending; 2025–26 shift to donations and payments to AI labs | [jpg](figures/congress-07-time-axis.jpg) · [png](figures/congress-07-time-axis.png) · [html](figures/congress-07-time-axis.html) |
| 08 | Which members the most kinds of connection touch | [jpg](figures/congress-08-member-type-heatmap.jpg) · [png](figures/congress-08-member-type-heatmap.png) · [html](figures/congress-08-member-type-heatmap.html) |
| 09 | Who spends on members, and what the record shows those committees received | [jpg](figures/congress-09-ie-committees-and-network-receipts.jpg) · [png](figures/congress-09-ie-committees-and-network-receipts.png) · [html](figures/congress-09-ie-committees-and-network-receipts.html) |
| 10 | Lobbyists' own money, by firm, cycle and recipient | [jpg](figures/congress-10-lobbyists-own-contributions.jpg) · [png](figures/congress-10-lobbyists-own-contributions.png) · [html](figures/congress-10-lobbyists-own-contributions.html) |
| 11 | The network's PACs and where they give | [jpg](figures/congress-11-corporate-pacs.jpg) · [png](figures/congress-11-corporate-pacs.png) · [html](figures/congress-11-corporate-pacs.html) |
| 12 | Where the principals' outside money went | [jpg](figures/congress-12-outside-money-flows.jpg) · [png](figures/congress-12-outside-money-flows.png) · [html](figures/congress-12-outside-money-flows.html) |
| 13 | Where network individuals' contributions land | [jpg](figures/congress-13-hard-money-by-vehicle-and-recipient.jpg) · [png](figures/congress-13-hard-money-by-vehicle-and-recipient.png) · [html](figures/congress-13-hard-money-by-vehicle-and-recipient.html) |
| 14 | Money by election cycle, one kind at a time | [jpg](figures/congress-14-dollars-by-cycle-and-type.jpg) · [png](figures/congress-14-dollars-by-cycle-and-type.png) · [html](figures/congress-14-dollars-by-cycle-and-type.html) |
| 15 | Travel and events: how the network appears | [jpg](figures/congress-15-travel-and-events.jpg) · [png](figures/congress-15-travel-and-events.png) · [html](figures/congress-15-travel-and-events.html) |
| 16 | What members say about the network, in public | [jpg](figures/congress-16-member-statements.jpg) · [png](figures/congress-16-member-statements.png) · [html](figures/congress-16-member-statements.html) |
| 17 | Members' bills, the lobbying that named them, and the fellows in their offices | [jpg](figures/congress-17-ai-bills-fellows-and-lobbying-on-members-bills.jpg) · [png](figures/congress-17-ai-bills-fellows-and-lobbying-on-members-bills.png) · [html](figures/congress-17-ai-bills-fellows-and-lobbying-on-members-bills.html) |
| 18 | What the network lobbies on | [jpg](figures/congress-18-lobbying-bills-and-issues.jpg) · [png](figures/congress-18-lobbying-bills-and-issues.png) · [html](figures/congress-18-lobbying-bills-and-issues.html) |
| 19 | Committees and offices buying from the AI labs | [jpg](figures/congress-19-ai-lab-vendors.jpg) · [png](figures/congress-19-ai-lab-vendors.png) · [html](figures/congress-19-ai-lab-vendors.html) |
| 20 | State money | [jpg](figures/congress-20-state-money.jpg) · [png](figures/congress-20-state-money.png) · [html](figures/congress-20-state-money.html) |
| 21 | The grants layer | [jpg](figures/congress-21-grants-to-intermediaries.jpg) · [png](figures/congress-21-grants-to-intermediaries.png) · [html](figures/congress-21-grants-to-intermediaries.html) |
| 22 | Who the network is, and where each appears | [jpg](figures/congress-22-network-roster.jpg) · [png](figures/congress-22-network-roster.png) · [html](figures/congress-22-network-roster.html) |
| 23 | What the record is made of | [jpg](figures/congress-23-record-composition.jpg) · [png](figures/congress-23-record-composition.png) · [html](figures/congress-23-record-composition.html) |
| 24 | The fellowship pipeline into offices | [jpg](figures/congress-24-fellowship-pipeline.jpg) · [png](figures/congress-24-fellowship-pipeline.png) · [html](figures/congress-24-fellowship-pipeline.html) |
| 25 | Outside spending for and against members | [jpg](figures/congress-25-ie-for-and-against-members.jpg) · [png](figures/congress-25-ie-for-and-against-members.png) · [html](figures/congress-25-ie-for-and-against-members.html) |
| 26 | Network witnesses before Congress: 73 appearances since 2015 | [jpg](figures/congress-26-committee-testimony.jpg) · [png](figures/congress-26-committee-testimony.png) · [html](figures/congress-26-committee-testimony.html) |
| 27 | 8 people sit across separate network organisations; funder staff sit on grantees' boards | [jpg](figures/congress-27-shared-officers.jpg) · [png](figures/congress-27-shared-officers.png) · [html](figures/congress-27-shared-officers.html) |
| 28 | The network lobbied all three state AI-safety bills, as a handful of clients among many | [jpg](figures/congress-28-state-ai-bill-lobbying.jpg) · [png](figures/congress-28-state-ai-bill-lobbying.png) · [html](figures/congress-28-state-ai-bill-lobbying.html) |
| 29 | The network reported 0.5% of 2025's AI-issue lobbying; the frontier labs 6% | [jpg](figures/congress-29-federal-ai-lobbying-baseline.jpg) · [png](figures/congress-29-federal-ai-lobbying-baseline.png) · [html](figures/congress-29-federal-ai-lobbying-baseline.html) |

Rules that bind every figure:

- One connection type per figure or per column. Types are never added together.
- Second-hop money (independent expenditures by committees the network gave to, and lobbyists' own contributions) is labelled as second hop. The network did not direct it.
- Only rows reviewed and bound as evidence are drawn on the money and connection figures. Repeated lines, restated filings and searches that found nothing are kept in the record and never counted.
- The figures name people only in public roles.

## Rebuild the figures

You need Python 3, and disk space for the checkout, the unpacked table, a Python environment and Chromium. The figures were rendered with Chromium through Playwright.

```
git clone https://github.com/kevinnbass/anthropic-network-money-congress
cd anthropic-network-money-congress
python3 -m venv .venv && . .venv/bin/activate
pip install playwright pillow
playwright install chromium

python3 scripts/setup_data.py                       # unpacks the one table stored gzipped
python3 scripts/build_join.py                       # optional: rebuilds the member table from the 14 source tables
python3 scripts/build_figures.py                    # figures 01-07, written into figures/
python3 scripts/build_figures2.py                   # figures 08-25
python3 scripts/build_figures3.py                   # figures 26-29
python3 scripts/audit.py                            # every row id a figure cites exists; every member total re-sums
```

To draw one figure, give its name: `python3 scripts/build_figures2.py congress-12-outside-money-flows`. The alternate views are `scripts/alt_network_money.py`, `scripts/alt_anthropic_money.py` and `scripts/alt_fig10.py`; they write into `figures-alt/`.

What to expect:

- **The `.html` pages come out byte for byte the same as the ones here**, except that figure 01 prints the date it was built.
- **The `.png` and `.jpg` files depend on your browser and fonts.** The ones here were rendered with Playwright and its Chromium on Linux. With another browser or font the pixels differ and a long label may wrap; the script stops if a page overflows.
- `build_join.py` writes `research/members_network.csv` and `research/timeline_all.csv` again. They come out the same as the ones here except for the build time they record.
- `audit.py` should end with `problems=0`.

The scripts are the project's own. Four things were changed so they run here: the path to the drawing library (which now calls the Python that runs it); the paths to five input files that live in the author's other projects (copied into `research/inputs/`); one read of the saved lobbying filings in figure 29's script (replaced by the small table `research/lda_filing_expenses.csv`, made from those filings); and `audit.py` no longer requires a second copy of the member table under another name.

## How the record was checked

Rows were collected from public sources (FEC, Senate and House lobbying and disclosure filings, IRS returns, USAspending, state registries, congressional records, organisations' own pages) by AI research agents, each row with its source's URL and an excerpt as fetched; the author keeps saved copies of the sources. Rows entered the tables through a row-by-row review of each batch by a separate agent. Independent audits then checked evidence rows against saved originals, in both directions: what was kept and what was removed. The measure below says how many. A correction never overwrites: the earlier row is archived and the change noted on the row.

The project measures itself against a written standard with a script. On 2026-11-30 at 12:35 UTC it printed:

```
== congress  bound rows 134,175  evidence rows 42,975
G1 PASS  drawn evidence document-checked 42,975/42,975 (100.0%); all evidence 100.0%
G2 PASS  errors disposed 33,034/33,034; errors+qualifications disposed 61,874/61,874 (100.0%)
G3 PASS  corrected rows archived 18,958/18,958 (ledger rows 19,002)
G4 PASS  audits 128: complete 62, well-formed closing line 128; incomplete and not carried to README/dispositions 0
G5 PASS  clean figures 29/29
```

G1 says how many of the evidence rows the 29 figures draw or count have a document check on file. Since figure 23 lists every row it counts, that is every evidence row in the record. Every one now has a document check on file. The last three were read by audits against their filings and left open; the forms written for them went through two independent reviews (30 of 32 lines confirmed, then 4 of 4), the confirmed changes were applied on November 28, and an audit then read the three rows as they stand: no error, and one qualification, the open rule question on advisory-council seats named in the list above. The Center for AI Policy's entry is bound to its own evidence (a November 2023 grant of $250,000 recorded by a network funder, 37% of the revenue on its 2023 return, and its own lobbying report for the last quarter of 2025) and is no longer counted as a funded group's political arm, which no filing showed; it keeps its place in figure 22. An adviser's quotation is the saved page's own sentence. A former official's entry gives the start and the end of his acting service from official records. Every error and qualification of every audit has a written ruling (G2); a ruling can say that work is carried forward, as it does for the table of figure readings named in the list above. The gates measure coverage: that each counted row was compared with its document and each finding ruled on. They do not say the work is finished: the list above says what is not yet corrected, reviewed or decided. Until that list is done, this update is not called verified.

## Names

The figures name people only in public roles. The tables carry the record as its public sources print it: contributors, lobbyists, staff, officers and witnesses appear as the FEC, lobbying, payroll, tax and congressional records name them, and each row carries the URL of its source. Two things were taken out of this copy: API keys in saved request URLs, and file paths on the author's machine. `SCRUB-LOG.csv` counts them.

## Alternate views

`figures-alt/` holds three more charts drawn from the same evidence rows by the same code. They are not among the 29 figures. On the record of November 28 they read $8.5M to 270 sitting members, $6.2M to 200 from 88 employees and the PAC, and $1.8M, with $1.2M in 2026 so far.

- `network-money-per-member`: the 40 sitting members receiving the most direct money in 2024–26, by giver.
- `anthropic-money-per-member`: the same for Anthropic employees and its PAC. It counts one employee per filed surname and first name.
- `congress-10-lobbyists-own-contributions-alt`: figure 10's money by firm, cycle and party. It draws only gifts dated while the lobbyist's firm was registered for a network client.

## Direct money per member

`network-money-per-member.png` and `.html` at the top level show the 40 sitting members receiving the most direct money from the network in 2024–26, by giver: $8.5M to 270 sitting members on the record as it stands on 2026-11-28. `data/contributions.csv` has one line per contribution the chart draws and `data/member_totals_by_entity.csv` its bar segments; `python3 scripts/alt_network_money.py --data data` writes all of them again. The same chart is in `figures-alt/`.

Figure 01's entry in [`FIGURES.md`](FIGURES.md) states the current counting rule, which includes gifts to a member's single-member joint fundraising committee and leadership PAC.

## Caveats

- A person's contribution is their own money, not their employer's. Employer strings are self-reported.
- A PAC's money comes from its members and is given by the PAC.
- Counts follow filing calendars and search depth, not activity. The 2026 cycle is open: its totals reflect the reports counted so far and can change with later filings and amendments.
- A blank means none found in the sources read, not none.

## Corrections

Open an issue naming the `row_id` and the source.
