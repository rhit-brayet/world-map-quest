# World Map Quest

A laptop-first geography game with 105 playable countries, real borders, typed naming questions, map-click locating questions, mixed rounds, and freestyle practice. No runtime package dependencies or paid map services are needed.

## Play and progress

Open https://rhit-brayet.github.io/world-map-quest/, or open `World-Map-Quest.html` in Edge/Chrome/Firefox. The website uses browser-local storage (`wmq-progress-v1`); each browser/profile/origin keeps separate progress. It does not synchronize automatically between devices or through the ChatGPT account. Before changing previews, browsers, or devices, use **Save / restore progress** to copy a save code. Import it at the new location once. Keep a backup even when using the permanent URL.

Imports preserve the higher per-skill point count and do not add duplicate histories. Invalid saves are rejected before changing mastery. Older save codes remain supported. The first-15 recovery button reconstructs only a tester's reported original completion; it does not recover inaccessible browser storage. Never upload a player's personal save into the public website source.

## Learning and chapters

Introduce countries five at a time. Each chapter grows from 5 to 10 to 15 countries. Moving to a new chapter begins with five new countries, while old mastery stays intact. Advance whenever ready; mastery is a recommendation rather than a gate. Revisit chapters, select a focused group, practice all introduced countries, or review mastered countries freely.

Each country tracks naming and locating independently. Three first-try successes in different rounds per skill earn mastery. An incorrect answer schedules one in-round retry after up to two other questions; retries teach without awarding mastery. Incorrect answers display red feedback. Locating corrections appear gold; successful answers turn green. A subsequent screen click advances after a correct locating answer, while misses require the Next country button. Active countries stay light green, mastered countries dark green, and surrounding countries gray.

### Country roster

| Chapter | Group | Countries |
| --- | --- | --- |
| Western Europe | 1 | France, Belgium, Netherlands, Germany, Switzerland |
| Western Europe | 2 | Luxembourg, Austria, Czechia, Poland, Denmark |
| Western Europe | 3 | Spain, Portugal, Italy, United Kingdom, Ireland |
| Northern & Eastern Europe | 4 | Norway, Sweden, Finland, Estonia, Latvia |
| Northern & Eastern Europe | 5 | Lithuania, Belarus, Ukraine, Moldova, Romania |
| Northern & Eastern Europe | 6 | Hungary, Slovenia, Croatia, Bosnia and Herzegovina, Serbia |
| Mediterranean & North Africa | 7 | Bulgaria, Greece, Albania, Montenegro, North Macedonia |
| Mediterranean & North Africa | 8 | Turkey, Cyprus, Malta, Andorra, Liechtenstein |
| Mediterranean & North Africa | 9 | Morocco, Algeria, Tunisia, Libya, Egypt |

| Caucasus & Middle East | 10 | Georgia, Armenia, Azerbaijan, Iran, Iraq |
| Caucasus & Middle East | 11 | Syria, Lebanon, Israel, Palestine, Jordan |
| Caucasus & Middle East | 12 | Saudi Arabia, Oman, Yemen, United Arab Emirates, Qatar |
| Central & South Asia | 13 | Afghanistan, Pakistan, Tajikistan, Uzbekistan, Turkmenistan |
| Central & South Asia | 14 | Kazakhstan, Kyrgyzstan, Mongolia, China, Russia |
| Central & South Asia | 15 | India, Nepal, Bhutan, Bangladesh, Sri Lanka |
| East & Southeast Asia | 16 | North Korea, South Korea, Japan, Taiwan, Philippines |
| East & Southeast Asia | 17 | Myanmar, Thailand, Laos, Cambodia, Vietnam |
| East & Southeast Asia | 18 | Malaysia, Singapore, Indonesia, Brunei, East Timor |
| Sahel & West Africa | 19 | Mauritania, Mali, Niger, Chad, Sudan |
| Sahel & West Africa | 20 | Senegal, Gambia, Guinea-Bissau, Guinea, Sierra Leone |
| Sahel & West Africa | 21 | Liberia, Ivory Coast, Ghana, Togo, Benin |

### Optional smart review

Smart review asks up to ten country/skill questions from introduced material. It prioritizes misses, skills below mastery, and older practice. Initial learning schedules review after one day; successful delayed reviews spread to 3, 7, 14, then 30 days. Misses remain eligible for extra practice. Review is optional; no daily streak, countdown, required return date, or mastery decay exists. Review history travels in save codes. Legacy saves without dates are treated as eligible for review.

## Map interaction

Country borders remain visible outside the active practice set. Practice view fits the current lesson; Whole world displays the entire source. Scroll or use buttons to zoom and drag to pan. Precision zoom magnifies the next clicked area without submitting an answer. Small-country circles provide larger targets for small countries across Europe, the Middle East, Asia, and West Africa when their shapes would be under 20 screen pixels; zooming further reveals their real outlines. Targets have no name labels during questions and are anchored to the main polygon's centroid.

## Build and source

- `work/app.js`: game rules, progression, map interactions, review, save import/export.
- `work/template.html`: interface and styling.
- `work/map-data.js`: Natural Earth geometry, bundled into the build.
- `work/build.py`: run `python work/build.py` to rebuild the standalone HTML.
- `work/verify.cjs`: run `node work/verify.cjs` for regression checks.
- `dist/index.html`: static website entry point in the hosted checkout.
- `.openai/hosting.json`: registered Sites project identity and static directory.

See `DEPLOY.md` for deployment status and publishing instructions. The generic source/web packages exclude private progress. Historical edit and checkpoint-generation scripts are not part of the hosted source.

## Verification and limits

Checks cover mastery across groups/chapters, 5/10/15 expansion, all-country queues, retained colors, wrong-answer corrections, click-to-advance guards, padded framing, precision zoom, tiny-country geometry, smart-review ranking and intervals, date export, aliases, score protection, recovery, cross-preview import, repeated-import protection, malformed-save atomicity, and reload initialization. Live browser checks cover map framing, active colors, naming feedback, chapter progression, and save preservation.

Country coverage is 105, not the whole world. Tiny-country tools cover 23 small or narrow countries. Typed spelling forgiveness permits one edit; it is not a full language-aware spelling engine. New countries and remaining small states will be added in later chapters. Flags, capitals, accounts, leaderboards, and multiplayer are outside the current scope.

## Map licensing and boundaries

Natural Earth Admin 0 1:50m country geometry, retrieved December 25, 2026:
https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_admin_0_countries.geojson

Public-domain terms: https://www.naturalearthdata.com/about/terms-of-use/

Boundary policy: https://www.naturalearthdata.com/about/disputed-boundaries-policy/

All 242 source features remain drawn. They include territories and disputed areas and are not a country count or the learning roster. Natural Earth follows de facto boundaries; display is not a political endorsement. Cyprus and Northern Cyprus are separate source polygons. Only Cyprus is in the current learning roster; the correction explains the source's division. Western Sahara remains a separate contextual feature. The simple projection is scaled for Europe and distorts world shapes near the poles. Palestine and Taiwan are separate learning entries matching the source polygons; this is not a statement about sovereignty. Lesson framing omits overseas pieces to keep regional lessons readable, but Whole world still shows them.
