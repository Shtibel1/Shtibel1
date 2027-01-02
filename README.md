<div align="center">

<img src="assets/banner.svg" alt="Nadav Shtibel — AI agents · MCP · automation · Hebrew tooling" width="100%"/>

**Full-stack engineer building AI agents, MCP servers and production web systems — Hebrew/RTL-first.**
<br/>שלום 👋 — I build tools that make agents reliable on real-world Israeli data.

[![GitHub](https://img.shields.io/badge/GitHub-Shtibel1-181717?logo=github)](https://github.com/Shtibel1)
[![obudget-mcp](https://img.shields.io/badge/latest-obudget--mcp-0284c7)](https://github.com/Shtibel1/obudget-mcp)

</div>

---

### ⚡ What I work on

- **AI agents & MCP** — tool-using agents, Model Context Protocol servers, multi-agent pipelines, voice/messaging integrations.
- **Full-stack platforms** — Next.js, Angular and ASP.NET Core apps; multi-tenant backends; RTL/Hebrew UX.
- **Data & automation** — feed ingestion, entity resolution on noisy data, CI/CD with GitHub Actions and AWS Amplify.

### 🚀 Featured projects

<table>
<tr>
<td colspan="2" valign="top">

#### [obudget-mcp](https://github.com/Shtibel1/obudget-mcp) · v0.2.0
MCP server for Israeli public money over the open BudgetKey API (מפתח התקציב), no API key: state budget items at every level from ministry to line item with allocated / revised / executed amounts, codes accepted in budget-book notation (`20.61`), year-by-year history back to 1997 with execution rate, year-over-year change and CAGR, and past years read correctly from BudgetKey's cross-year redirects; comparisons across ministries and years with shares of the state budget and inflation-adjusted growth using the CBS consumer price index. Follows the money to organizations — companies, non-profits and municipalities with what each received and their top government payers by topic — and searches procurement contracts (sort by volume, active only), support grants (תמיכות), tenders and exemptions, government decisions, Finance Committee budget transfers (העברות תקציביות) and municipal budgets per city, plus `search_everything` across all eight datasets and guarded read-only SQL (`run_sql`, `list_tables`, `describe_table`) for aggregations. 16 tools, resources and templates and a `budget_deep_dive` prompt; 153 tests replay recorded API responses; stdio or stateless Streamable HTTP, with Docker.

`TypeScript` `MCP` `Elasticsearch API` `SQL` `Streamable HTTP` `Docker` `open-data`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [mcp-probe](https://github.com/Shtibel1/mcp-probe) · v0.2.0
CLI and TypeScript library for auditing MCP servers over stdio and Streamable HTTP. Lints tools, resources and prompts with 14 rules (missing descriptions, `required` fields that do not exist, untyped arrays, duplicate names...), estimates what each tool costs in context against 128k and 200k windows, and runs declarative YAML/JSON contract tests with text, regex, JSON-path, latency and expected-error checks. New in v0.2.0: catalog snapshots and a breaking-change diff that catches removed tools, new required inputs and narrower types or enums, with token deltas per tool. Reports as terminal output, JSON, Markdown for GitHub step summaries or JUnit XML, with exit codes made for CI. 295 tests, including end-to-end runs against real MCP servers over both transports.

`TypeScript` `MCP` `CLI` `Zod` `Contract testing` `Vitest` `CI/CD`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [sefaria-mcp](https://github.com/Shtibel1/sefaria-mcp) · v0.4.0
MCP server for the Sefaria library of Jewish texts (ספריא): Tanakh, Talmud, Mishnah, Midrash, Halakhah and thousands of commentaries in the original Hebrew/Aramaic and in English. References are resolved from messy input (`bava metzia 59b`, `רש"י על שמות ג:יד`), passages come back as clean numbered segments (footnotes and HTML stripped, niqqud kept) with the exact edition and **license of every version**, and full-text search is lemmatised in Hebrew and English with category filters. It also shows what is connected to a verse (Rashi, Ramban, Ibn Ezra, Targum, Midrash, Chasidut... with their text), topic pages with key sources, Hebrew/Aramaic lexicon entries (BDB, Klein, Jastrow) and the learning calendar — this week's parasha with aliyot, haftarah, Daf Yomi, Daily Mishnah and Rambam — for Israel or the Diaspora. 16 tools (including community source sheets via `search_sheets`, `get_related_sheets`, `get_sheet` and `sefaria://sheet/{id}`, and digitized manuscript pages via `get_manuscripts` and `sefaria://manuscripts/{ref}`), resources and templates, plus MCP prompts for guided study (a passage from five angles, today's Daf Yomi or parasha resolved from the calendar, topics, word studies) with argument completion; 85 tests replay recorded API responses; stdio or stateless Streamable HTTP, with Docker.

`TypeScript` `MCP` `REST API` `Streamable HTTP` `Docker` `Hebrew`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [knesset-mcp](https://github.com/Shtibel1/knesset-mcp) · v0.6.0
MCP server for the Israeli Knesset's open data (הכנסת): seats per faction and a one-call snapshot of the current Knesset, members found by Hebrew name in any word order with their faction and roles, bills (הצעות חוק) filtered by title, kind, legislative status or initiator and shown with committee, law number, named initiators and documents, who sits on each committee on any date (chair, members, substitutes and seats per faction), committee sessions with full agendas for the coming week, plenum sessions, plenum votes since 2003 with the tally, a per-faction breakdown (each member's faction on the day of the vote) and every member's vote, members' voting records, the register of Israeli laws including the Basic Laws, and parliamentary questions (שאילתות) by ministry and answer status. It joins the Knesset's lookup tables for you and works around the OData service's quirks (100-row pages, an HTTP 473 on valid filters, a ~2 KB URL limit). Member voting statistics — votes cast, participation and faction loyalty across faction switches with breakaway votes. Bill legislative history timeline (`get_bill_history`) combining committee sessions, plenum readings, votes and Reshumot publication. New in v0.6.0: secondary legislation (חקיקת משנה) — `search_secondary_laws` and `get_secondary_law` (and `knesset://secondary-law/{id}`) find regulations and orders by authorizing law, regulator, committee, status and publication date, with each instrument's proceedings, votes, related legislation and documents. 20 tools, resources and templates; 110 tests replay recorded API responses; stdio or stateless Streamable HTTP, with Docker.

`TypeScript` `MCP` `OData` `Streamable HTTP` `Docker` `open-data`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [cbs-mcp](https://github.com/Shtibel1/cbs-mcp) · v0.6.0
MCP server for the Israel Central Bureau of Statistics price indices: the CPI (מדד המחירים לצרכן) and ~1,350 other indices (housing, construction inputs, producer prices...) with English/Hebrew search, history that stays correct across CBS base changes, multi-index comparison, a one-call CPI summary and a הצמדה למדד calculator. It links by index month locally or by the index known on a date through the official CBS calculator, and the two agree to the agora (100 ₪, 11/2019 → 11/2025 = 117.25 ₪). Year-by-year inflation tables back to 1951 with the Bank of Israel 1–3% target check, and (v0.3.0) linked payment schedules — rent or contractor instalments, each payment linked to the index known on its date, with linkage differentials, totals and estimates for future payments, matching the official calculator. Real vs nominal change (v0.4.0, שינוי ריאלי) — did a salary, rent or price keep up with inflation, in today's shekels. Home prices by district (v0.5.0, מדד מחירי דירות) — the national, new-dwellings and six district indices in one call, with the 12-month change CBS doesn't publish for districts (matching its press release), a ranking and the change since any earlier period, handling the index's bi-monthly, three-months-late publication calendar and provisional values. New in v0.6.0: rent and housing services inside the CPI (דיור ושכר דירה) — the housing group with rent, owner-occupied housing services and other housing expenses plus dwellings maintenance, each against the headline CPI in percentage points, a rent-vs-owned gap and chain-linked change since any month back to 1983. 142 tests replay recorded API responses; runs over stdio or stateless Streamable HTTP, with Docker.

`TypeScript` `MCP` `Streamable HTTP` `Docker` `fintech` `open-data`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [hebrew-il-mcp](https://github.com/Shtibel1/hebrew-il-mcp) · v0.10.0
MCP server giving AI agents deterministic Israeli & Hebrew tools (stdio or stateless Streamable HTTP): ת״ז / ח.פ validation, phone normalization, Israeli IBAN, plates, postal codes / city lookup (מיקוד), date-aware מע״מ, bank holidays / business days, Hebrew calendar, gematria, and MCP resources (`hebrew-il://today` in Israel time, VAT history, bank codes, localities, holidays per year). New in v0.10.0: `validate_israeli_bank_account` validates Israeli domestic bank accounts against the official MASAV (May 2025) check-digit specification across all 24 participants (traditional banks, One Zero, Bank Esh, and PSPs) and returns the computed Israeli IBAN. Also `fix_keyboard_layout` (ג'יבריש) and numbers / shekel amounts in Hebrew words (סכום במילים). 19 tools, 163 tests.

`TypeScript` `MCP` `Zod` `Vitest`

</td>
<td width="50%" valign="top">

#### [il-opendata-mcp](https://github.com/Shtibel1/il-opendata-mcp) · v0.8.0
MCP server for data.gov.il (CKAN) so agents can browse publishing ministries, search datasets (with organization, tag, format filters and recency sorting), inspect resources and query datastore records. v0.8.0 adds `search_datasets` tag/format filtering, `recent`/`newest` sorting with `metadata_modified`, and four MCP prompts with argument completion (`explore_dataset`, `find_datasets`, `compare_by_field`, `audit_resource_quality`). Joins `profile_resource`, `count_records`, `list_field_values`, MCP resources and a shared response cache; stdio or stateless Streamable HTTP with hardened Docker image and Render deploy.

`TypeScript` `MCP` `CKAN` `Streamable HTTP` `Docker` `open-data`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [il-transit-mcp](https://github.com/Shtibel1/il-transit-mcp) · v0.3.0
MCP server for Israeli public transit powered by the Open Bus Stride API (GTFS + SIRI, no API key): bilingual Hebrew/English operator lookup (Egged, Dan, Israel Railways, Kavim, Metropoline, Cfir, Dankal...), route search with parsed `<->` origin/destination and GTFS route type labels, stop search by 5-digit MOT code (`מק"ט תחנה`) or hyphen-normalized Hebrew city, nearby-stop geo search by coordinates and radius with walking-time estimates, stop-level timetables within a bounded Israel-time window, direct-trip search between two stops (ride/stop-sequence join that respects boarding and alighting restrictions, fastest trip and per-line travel times), route-level scheduled departures with Israel-time formatting and average headway, ordered stop-by-stop ride itineraries, planned-vs-actual route reliability (execution rate, ghost buses, on-time/early/late buckets, avg/median/p90/max delays), national operator performance scorecards, and real-time SIRI GPS vehicle locations with speed and active-vehicle summaries. 13 tools and 2 MCP resources (`transit://operators`, `transit://reliability/yesterday`); 100 offline tests replay recorded live Stride API responses; stdio or stateless Streamable HTTP, with non-root Docker.

`TypeScript` `MCP` `GTFS` `SIRI` `Streamable HTTP` `Docker` `open-data`

</td>
<td width="50%" valign="top">

#### [boi-mcp](https://github.com/Shtibel1/boi-mcp) · v0.6.0
MCP server for Bank of Israel public data: official representative exchange rates (שערים יציגים) for 14 currencies, rate on any date with previous-business-day fallback, history with min/max/change, ILS and cross-currency conversion, multi-currency comparison against the shekel (volatility, max drawdown, basket move), the shekel's nominal effective (trade-weighted) exchange rate index, the BOI policy interest rate with every change in basis points, and (v0.4.0) inflation expectations from four sources checked against the 1–3% target plus the nominal/real zero-coupon government yield curve with break-even inflation per tenor, curve shape and 12-month changes. New in v0.5.0: USD/ILS volatility — weekly implied volatility from OTC options against the advanced- and emerging-market averages, next to realized 20-day volatility, with the implied-minus-realized gap and a low/normal/elevated regime. New in v0.6.0: the Economic Activity Index (מדד הפעילות הכלכלית) via get_economic_activity / boi://economic-activity — monthly change and 3-month moving average against the BOI's long-term-average and quartile benchmarks, with a pace from contraction to strong and the component contributions of the trend and ten indicator groups. Straight from the BOI SDMX API, no key; MCP resources, a shared TTL response cache, stdio or stateless Streamable HTTP, hardened Docker image.

`TypeScript` `MCP` `SDMX` `Streamable HTTP` `Docker` `fintech`

</td>
</tr>
<tr>
<td valign="top">

#### [Invoice Scan](https://github.com/Shtibel1/account-management)
Hebrew invoice OCR and validation pipeline for bookkeeping firms: multi-agent LLM extraction, VAT checks and a review UI.

`Next.js` `LangGraph` `Supabase` `AWS`

</td>
<td valign="top">

#### [Alex (סל חדרה)](https://github.com/Shtibel1/Alex)
Supermarket basket price comparison across 10 Israeli chains, built on the official Price Transparency XML/GZIP feeds, with fresh-produce matching and promo parsing. Rebuilt every morning by GitHub Actions; unreachable portals now fail in seconds instead of stalling the run. [Live site](https://shtibel1.github.io/Alex/).

`Python` `Vanilla JS` `GitHub Actions`

</td>
</tr>
<tr>
<td valign="top">

#### [DunFlow](https://github.com/Shtibel1/DunFlow)
Metadata-driven workflow engine: task types, transitions and required fields live in the database, so new workflows ship without code changes.

`.NET 9` `EF Core` `xUnit`

</td>
<td valign="top">

#### [InstallersApi2](https://github.com/Shtibel1/InstallersApi2) + [installers](https://github.com/Shtibel1/installers)
Multi-tenant field-service dispatch platform: JWT tenant routing, WebSocket updates, stock auditing, contractor settlements and an RTL Angular client.

`.NET 8` `WebSockets` `Angular`

</td>
</tr>
<tr>
<td valign="top">

#### [ChessApi](https://github.com/Shtibel1/ChessApi)
Object-oriented ASP.NET Core REST API for chess board state and piece-movement validation.

`C#` `ASP.NET Core` `OOP`

</td>
<td valign="top">

#### [il-basket-compare](https://github.com/Shtibel1/il-basket-compare)
Nationwide grocery basket comparison across 18 Israeli supermarket chains, rebuilt daily from Price Transparency Law feeds into per-city shards on GitHub Pages, with a per-chain data-quality report in every run; one broken portal or branch file costs only that branch, pinned down by offline pipeline tests and a lint gate in CI. [Live site](https://shtibel1.github.io/il-basket-compare/).

`Python` `GitHub Actions` `GitHub Pages` `open-data`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [il-consumer-agent](https://github.com/Shtibel1/il-consumer-agent) · v0.4.0 · [live demo](https://shtibel1.github.io/il-consumer-agent/)
Hebrew RTL customer-service agent for Israelis vs. large companies: classifies the issue, drafts a complaint citing consumer-protection law, tracks it through an SLA-aware state machine, and learns per-company playbooks from every outcome (persisted, de-duplicated learning loop). v0.2.0 adds a validator for the open company knowledge base that CI runs on every change: every fact needs an https source, Israeli phone/fax formats, sequential escalation ladders and coherent SLAs, with errors reported down to the exact field. v0.3.0 adds a ladder-aware escalation planner that names the real next step (service manager → ombudsman → regulator) and its best written channel, resets the SLA clock per escalation step, and points to the regulator's complaint page once the ladder is used up. New in v0.4.0: local backup and restore of all requests and learned outcomes as a JSON file, with full validation, a preview and a non-destructive merge.

`React 19` `TypeScript` `Zustand` `Vitest` `RTL`

</td>
</tr>
</table>

### 🧰 Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776ab?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)
<br/>
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?logo=react&logoColor=61dafb)
![Angular](https://img.shields.io/badge/Angular-dd0031?logo=angular&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-0f172a?logo=tailwindcss&logoColor=38bdf8)
![.NET](https://img.shields.io/badge/.NET-512bd4?logo=dotnet&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-1c1c1c?logo=supabase&logoColor=3ecf8e)
![SQL Server](https://img.shields.io/badge/SQL_Server-cc2927?logo=microsoftsqlserver&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232f3e?logo=amazonwebservices&logoColor=ff9900)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088ff?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?logo=docker&logoColor=white)
<br/>
![MCP](https://img.shields.io/badge/MCP-8b5cf6)
![Playwright](https://img.shields.io/badge/Playwright-2ead33?logo=playwright&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000)
![Twilio](https://img.shields.io/badge/Twilio-f22f46?logo=twilio&logoColor=white)

<div align="center"><sub>Built in Israel 🇮🇱 · תודה שעברת</sub></div>
