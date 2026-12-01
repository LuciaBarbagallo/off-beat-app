# Off-beat PRD: Weather × Mood × Music

Dec 1, 2026 · Lucia

## Summary

Off-beat is a mobile-first website that turns the day's forecast into a soundtrack, chosen by the weather, how the person feels and how they want to feel. Version one is a responsive website with location-based weather, mood selection, four listening intentions and hand-curated playlists that open in Spotify or Apple Music.

It is a lifestyle and wellbeing tool, not a medical treatment, and makes no health claims. Status: draft for review. Nothing is built until this PRD is agreed.

## Users and problem

The core moment is a dark, cold, grey morning when someone feels sluggish but still has to get to work or school. Music is already many people's companion on those commutes and walks; Off-beat makes choosing it fit the day.

| Group | Who | Where music fits |
| --- | --- | --- |
| A: younger | Teenagers (13+) and young adults | Commuting, walking or time alone |
| B: adults | Working adults and older people, up to about 80 | Getting going on dark mornings, routines |

Both groups feel mild, weather-related dips: less energy or motivation on grey, rainy days. The first markets are northern latitudes with long dark winters: the UK, Scandinavia, Iceland and northern Italy.

Not for: clinical SAD treatment. The app should welcome people with SAD without promising relief.

Tiebreak rule for version one: when the groups' needs conflict, design for the most accessible option (large, clear, simple).

## Main user journey

The forecast and two quick choices lead to a playlist.

1. Open Off-beat.
2. Share location? **Yes:** see the local forecast. **No:** allow location and try again (mood and intention still work without a forecast).
3. See the local forecast.
4. Pick a mood.
5. Pick an intention.
6. See curated playlists.
7. Play in the app with Spotify's player, or open in Spotify or Apple Music.

Location comes only from the phone. Declining means no forecast until it is allowed, but mood and intention still lead to playlists. Weather-first and mood-first discovery use the same choices, so either can start the journey.

## Version one requirements

| # | Requirement | Notes |
| --- | --- | --- |
| R1 | Responsive website, mobile first | Works in any phone or desktop browser |
| R2 | Local forecast on opening | Phone location (GPS) only, no typed town. If location is off, explain how to allow it, offer Try again, and keep music choices usable |
| R3 | Mood selection | Five words (Tired, Flat, Calm, Restless, Fine), plus a box to type a mood in your own words, matched on the device; crisis words show support contacts. An optional "How did you sleep?" (Badly, Okay, Well) gently steers picks and is kept for that day only. An optional watch check-in lets people tap the stress (Low, Medium, High) and energy (Low, Okay, High) their own smartwatch shows; playlists re-pick instantly, nothing is read from the watch |
| R4 | Four intentions | Lift my mood, Make me more active, Match my mood, Help me reflect |
| R5 | Curated playlist suggestions | The intention picks the playlist family; weather and mood narrow it. About 12 to 20 existing public playlists in total |
| R6 | Open in Spotify or Apple Music | Play here with Spotify's embedded player inside the card; links to Spotify and Apple Music remain |
| R7 | Personal taste | Person picks favourite genres or artists in the app; used to choose between playlists. See below |

### Personal taste and Spotify's limits

Spotify has tightened what new apps can do. Since November 2024, new apps cannot use its Recommendations, Audio Features or Audio Analysis features, which judged a track's mood and energy ([Spotify](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api)). Since February 2026, an app still in development mode needs the owner to have Premium and allows only five signed-in users ([Spotify](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security)). Leaving development mode requires meeting Spotify's much stricter extended-access criteria.

Decided for version one: taste comes from a few in-app choices (genres, a couple of favourite artists), which works for everyone and for Apple Music users too. An optional Spotify sign-in that reads someone's top artists can be tried with up to five testers as a side experiment, not a launch feature.

## Accessibility and privacy

Accessibility (target WCAG 2.2 AA):

- Large, readable text that scales with the phone's settings
- High contrast in both light and dark themes; dark by default on dark mornings is an option to test
- Every choice is a tappable word, never only an icon or a colour
- Full keyboard and screen-reader support, with clear labels on every control
- Motion can be turned off and respects the phone's reduce-motion setting
- Plain, warm language: no scores, no diagnoses, no "you seem sad"

Privacy:

- Suitable for ages 13 and over; no advertising or tracking
- No account needed; choices are kept on the device only
- Location is used once to fetch the forecast and is not stored
- Mood choices are never sent anywhere except anonymous study answers that testers agree to

## Out of scope for version one

- Energetic-to-reflective slider (planned for version two)
- Morning notification and wake-up alarm
- User accounts, saved history and sharing
- Our own music player (in-app listening now uses Spotify's embedded player, loaded only on tap)
- Automatically generated or AI-built playlists
- Native iPhone and Android apps, and smartwatch data (sleep, heart rate, steps). Reading Apple Health or Health Connect needs a native app; health data needs explicit consent and a privacy review; judging health conditions risks medical-device rules. Revisit in version two if the study shows demand
- Any health, therapy or mood-improvement claims

## Assumptions and open questions

The riskiest belief is A1; the study is designed mainly to test it.

| # | Assumption we cannot yet prove | How we learn |
| --- | --- | --- |
| A1 | Music chosen around weather and mood feels more fitting, or helps more, than people's usual music | Study: relevance ratings and interviews |
| A2 | People will open a weather-and-music site on winter mornings without a reminder | Study: voluntary return rate |
| A3 | Four intentions and a short mood list are enough choice without feeling complicated | Study: usability observations |
| A4 | 12 to 20 curated playlists feel varied enough for two weeks | Study: "heard this before" feedback |
| A5 | A few in-app taste choices make suggestions feel personal enough | Study: compare with the up-to-five Spotify sign-in testers |
| A6 | One design can serve teenagers and people near 80 | Recruit across ages; watch where each group struggles |

Open questions:

- Decided: playlists are existing public playlists on Spotify and Apple Music, chosen and mapped to each intention. Still open: who keeps the mapping up to date if a playlist is removed?
- Which weather service, and does its licence allow this use?
- Is linking to Apple Music as easy as Spotify for every playlist?

## Validation plan

A two-week winter-morning study with 8 to 12 participants from both groups decides whether to build further. Participants use the site on their own phones each morning; a short interview opens and closes the study.

| Objective | Measure | Proposed signal of success |
| --- | --- | --- |
| Relevance of weather-based suggestions | 1 to 5 "fits my day" rating after each visit | Average 4 or above |
| Value of personal taste | Ratings with and without taste choices; interviews | Clearly higher with taste |
| Voluntary return | Mornings visited per week, no reminders | Most participants visit 3 or more mornings a week in week 2 |
| Music and described mood | One-tap "how do you feel now?" before and after | Direction of change, read as a signal only, never as proof |
| Usability and accessibility | Observed first use; tasks completed unaided | Every participant reaches a playlist unaided in under a minute |

The success thresholds are proposals to agree before the study starts, so results are judged against them honestly.

## Decisions to agree before building

- [ ] Personal taste in version one comes from in-app choices, with Spotify sign-in only as a five-tester experiment
- [ ] The intention picks the playlist; weather and mood narrow it, with 12 to 20 playlists in total
- [ ] Minimum age 13, no accounts, nothing stored off the device
- [ ] The success thresholds in the validation plan
- [ ] This PRD is agreed and building can start in the off-beat folder
