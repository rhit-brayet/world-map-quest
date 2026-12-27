# World Map Quest

A laptop-first geography game with 197 playable countries, real borders, typed naming questions, map-click locating questions, mixed rounds, and freestyle practice. No runtime package dependencies or paid map services are needed.

## Play and progress

Open https://rhit-brayet.github.io/world-map-quest/, or open `World-Map-Quest.html` in Edge/Chrome/Firefox. The website uses browser-local storage (`wmq-progress-v1`); each browser/profile/origin keeps separate progress. It does not synchronize automatically between devices or through the ChatGPT account. Before changing previews, browsers, or devices, use **Save / restore progress** to copy a save code. Import it at the new location once. Keep a backup even when using the permanent URL.

Imports preserve the higher per-skill point count and do not add duplicate histories. Invalid saves are rejected before changing mastery. Older save codes remain supported. The first-15 recovery button reconstructs only a tester's reported original completion; it does not recover inaccessible browser storage. Never upload a player's personal save into the public website source.

## Learning and chapters

Introduce countries five at a time. Most chapters grow from 5 to 10 to 15 countries; the final regional sets use a few smaller or larger groups to complete the roster. Moving to a new chapter begins with its first regional group, while old mastery stays intact. Advance whenever ready; mastery is a recommendation rather than a gate. Revisit chapters, select a focused group, practice all introduced countries, or review mastered countries freely.

Each country tracks naming and locating independently. Three first-try successes in different rounds per skill earn mastery. An incorrect answer schedules one in-round retry after up to two other questions; retries teach without awarding mastery. Incorrect answers display red feedback. Locating corrections appear gold; successful answers turn green. A subsequent screen click advances after a correct locating answer, while misses require the Next country button. Active countries stay light green, mastered countries dark green, and surrounding countries gray.

### Completing the world

Mastering the final country in both skills opens a congratulations dialog with a world-mastery badge and brief confetti. Motion respects the browser's reduced-motion preference, and no audio plays. Completion is acknowledged once per roster size, saved locally and in portable save codes. Older fully completed saves celebrate once when loaded. Keep exploring closes the dialog; Review my mastered countries starts the chosen review length. A permanent replay button appears after full mastery. Resetting progress resets the celebration acknowledgment.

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

| Central Africa & Horn | 22 | Nigeria, Burkina Faso, Cameroon, Central African Republic, Equatorial Guinea |
| Central Africa & Horn | 23 | Gabon, Republic of the Congo, Democratic Republic of the Congo, Angola, Sao Tome and Principe |
| Central Africa & Horn | 24 | South Sudan, Ethiopia, Eritrea, Djibouti, Somalia |
| East & Southern Africa | 25 | Uganda, Kenya, Rwanda, Burundi, Tanzania |
| East & Southern Africa | 26 | Zambia, Malawi, Zimbabwe, Botswana, Lesotho |
| East & Southern Africa | 27 | Namibia, South Africa, Eswatini, Mozambique, Madagascar |
| Islands & remaining neighbors | 28 | Cape Verde, Comoros, Mauritius, Seychelles, Maldives |
| Islands & remaining neighbors | 29 | Iceland, Slovakia, Kosovo, Monaco, San Marino, Vatican City |
| Islands & remaining neighbors | 30 | Kuwait, Bahrain |
| North & Central America | 31 | Canada, United States of America, Mexico, Guatemala, Belize |
| North & Central America | 32 | Honduras, El Salvador, Nicaragua, Costa Rica, Panama |
| North & Central America | 33 | Cuba, Jamaica, Haiti, Dominican Republic, The Bahamas |
| Caribbean & northern South America | 34 | Saint Kitts and Nevis, Antigua and Barbuda, Dominica, Saint Lucia, Saint Vincent and the Grenadines |
| Caribbean & northern South America | 35 | Grenada, Barbados, Trinidad and Tobago, Guyana, Suriname |
| Caribbean & northern South America | 36 | Colombia, Venezuela, Ecuador, Peru, Bolivia |
| South America & Oceania | 37 | Brazil, Paraguay, Uruguay, Argentina, Chile |
| South America & Oceania | 38 | Australia, New Zealand, Papua New Guinea, Solomon Islands, Vanuatu |
| South America & Oceania | 39 | Fiji, Tonga, Samoa, Tuvalu, Kiribati |
| Micronesian island countries | 40 | Palau, Federated States of Micronesia, Marshall Islands, Nauru |

### Optional smart review

Review includes **only fully mastered countries** (three naming and three locating successes). Choose any number of countries from 1 to 197, or use **Review all mastered**. Each selected country gets one naming and one locating question, so 10 countries means 20 initial questions. The game caps the selection at the number mastered; missed questions receive useful retries. Review chooses countries across all chapters, prioritizing misses and older/due review while filling the requested count even when nothing is due. It never removes mastery.

The length preference and review history autosave and travel in portable save codes. Older saves default to 10 countries. There is no daily streak, required return date, or mastery decay.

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

The complete learning roster contains 197 entries: 193 UN members plus Vatican City and Palestine, with Kosovo and Taiwan as additional map-learning entries. Territories remain context rather than extra mastery requirements. Tiny-country tools cover all 197 entries when their main polygon would be too small to select. Typed spelling forgiveness permits one edit; it is not a full language-aware spelling engine. The smaller final groups contain six, two, and four countries to finish their regional sets. Flags, capitals, accounts, leaderboards, and multiplayer are outside the current scope.

## Map licensing and boundaries

Natural Earth Admin 0 1:50m country geometry, retrieved December 25, 2026:
https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_admin_0_countries.geojson

Public-domain terms: https://www.naturalearthdata.com/about/terms-of-use/

UN roster references: https://www.un.org/en/about-us/member-states and https://www.un.org/en/about-us/non-member-states

Boundary policy: https://www.naturalearthdata.com/about/disputed-boundaries-policy/

All 242 source features remain drawn. They include territories and disputed areas and are not a country count or the learning roster. Natural Earth follows de facto boundaries; display is not a political endorsement. Cyprus and Northern Cyprus are separate source polygons. Only Cyprus is in the current learning roster; the correction explains the source's division. Western Sahara remains a separate contextual feature. Somaliland remains outlined as supplied by Natural Earth, but its shape counts as Somalia in this learning roster; both pieces share Somalia feedback and mastery. The simple projection distorts world shapes near the poles. Pacific lessons shift the map seam to keep date-line islands together; Whole world restores the usual map. Palestine and Taiwan are separate learning entries matching the source polygons; this is not a statement about sovereignty. Lesson framing omits overseas pieces to keep regional lessons readable, but Whole world still shows them.
