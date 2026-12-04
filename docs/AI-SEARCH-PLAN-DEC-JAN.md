# AI search plan, Dec 2026 - Jan 2027 (and dashboard critique)

Written 4 Dec 2026. Goal from the owner: County should be named in ChatGPT, Google AI Overviews / AI Mode,
Copilot and other AI answers for **general** searches (no County or project name), e.g. "best builders in Noida".
Backlinks: strategy to be discussed later.

## Where we stand (Nov 2026, verified)
- Google AI Overviews + AI Mode clicks 414 -> 512 (Search Console Generative AI report, UI only).
- Copilot citations 236 in Nov (Clarity), **0 from general searches**; only "county group" and "county 107 noida".
- OpenSEO 1 Nov: County named in 13 of 38 AI answers; 0 of 9 Gurgaon answers.
- General searches where County already shows (data/generic_queries_nov.csv, 50+ impressions):
  3,936 impressions, 36 clicks (0.9%), average position about 7.
- Google's own "NON_BRANDED" label counts project names ("ivory county") as non-branded; do not use it
  as "general". Classify by hand: no County / project name.

## Plan
1. Four answer pages: best builders / real estate companies in Noida; luxury apartments in Noida;
   ready-to-move flats in Noida & Greater Noida; flats in Gurgaon Sector 88A. Direct 2-3 line answer first,
   comparison table, RERA ids, prices, possession dates, FAQ + schema.
2. Home and who-we-are (already cited by Copilot): quotable facts (founding year, projects delivered,
   families, RERA ids, awards), Organization schema.
3. Project pages: fact block + FAQ schema; Cocoa and Cleo first.
4. Third-party presence AI reads: list articles, 99acres / MagicBricks / Housing, Google Business Profile.
5. Measure monthly with free reports (Search Console Generative AI, Clarity AI Visibility, Bing AI
   Performance, GA4 AI Assistant). OpenSEO paid check needs 90 credits by 31 Dec.

## January targets
| Measure | Nov | Jan target |
|---|---|---|
| Clicks, general searches (list) | 36 | 100 |
| Avg position, general searches | ~7 | <=5 |
| Copilot citations from general searches | 0 | >0 |
| Google AI clicks | 512 | 600 |
| Forms from Google search | 6 | 10 |
| Site avg position | 8.3 (28-30 Nov) | ~5.8 |

## Critique of our dashboards (roast) and fixes
| Problem | Fix |
|---|---|
| Three dashboards (Sep-Oct artifact, Explorer, Sheet), no clear home | One monthly report page (dashboard/nov-2026-report.html); Sheet stays daily home |
| Month views showed changes / % | Month views show only that month; changes only in Compare |
| GA "organic" taken at face value | Ad leak flagged in channel table and Checks |
| Google's non-branded label misread | General searches classified by hand |
| No AI-search measures | AI section from 4 free sources + target list |
| One-source numbers | Checks table: every headline number vs a second source |
| No owner / target / date | Dec-Jan plan with targets |
| No daily view | Daily chart, 8 Nov dip and 28 Nov slip visible |
| CRM "Organic" read as Google | Labelled "not paid"; CRM team asked to tag website leads |

Still weak (next): Google AI clicks have only one source (UI); project click groups are hand-summed;
GSC Wizard not connected (/mcp); no backlink data yet.
