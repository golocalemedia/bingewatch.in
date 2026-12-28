# BingeWatch features

Every feature below can be switched off in feeds.json under "features" (set it to false). The change shows at the next 5-minute update.

| Switch | What it does |
|---|---|
| tonightsPick | Home page picker: choose a mood and how much time you have, get one show to watch. |
| quiz | Quiz of the day: guess the show from three clues, with a daily streak. Questions are in content.json. |
| fanBadges | Fan level badges (first save, 3-day and 7-day streaks, tracker). Kept on the visitor's device. |
| episodeTracker | "Watched up to episode" counter on every fan hub. Kept on the visitor's device. |
| trailerPreview | Hover a trailer card for a muted quick preview; tap or click plays it with sound. |
| countdown | Countdown to the next big season premiere and to each show's next episode. |
| dropsCalendar | "Drops this week" day tabs on the home and section pages. |
| summaries | "Binge it in 60 seconds" cards, written by us in content.json. |
| ratings | Star ratings and emoji reactions on fan hubs (needs the Firebase settings filled in). No comments or text. |
| search | Search box in the header. |
| surpriseMe | "Surprise me" button that opens a random fan hub. |
| installApp | Lets visitors add BingeWatch to their phone's home screen like an app. |
| videoAd | In-article video ad, muted, plays when half on screen (needs a VAST tag in ads.videoAdTag). |
| interstitialAd | Google's full-screen ad shown between page visits (Google controls how often). |
| anchorAd | Google's sticky ad at the bottom of the screen on phones. |
| sideRailAds | Google's side-rail ads on wide screens (1500 px and up). |
| movies | Movies page and a page for every listed movie: Top 10 now, Top 10 Indian, New on OTT, Coming soon, movie trailers and news. List from Wikidata, summaries from Wikipedia (credited). R-rated, adult, horror and crime films are left out. Refreshed hourly. |
| indianPicks | "Top picks from India" on the OTT, Series and Sitcoms pages and "Trending in India" on the home page. Indian fan favourites are in content.json (marked "india": true). |
| events | Live events and concerts page for India, the US and the UK, plus "Live events coming up" on the home page. The list is in events.json and needs updating once a month. Past events drop off by themselves. |

Always on: section menus with each Top 10, fan hubs for every listed show, Watch on platform buttons, image credits, brand-safety filters, My list.

## Ideas for later (not built)
- New-episode alerts by web push or a weekly email ("your shows are back"). Needs a push or email service.
- Weekly "Binge Wrapped" share card from a visitor's list and streak.
- "Which character are you?" fan quizzes per fandom.
- Movie posters (needs a source with a poster licence for ad-supported sites, such as TMDB's commercial plan).
- Automatic US and UK event listings (Ticketmaster's free API terms don't allow earning money from its data, so events.json is checked by hand).
- Written reviews and comments: only with pre-moderation, a toxicity check and a person approving each post.
