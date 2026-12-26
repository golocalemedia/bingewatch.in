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

Always on: section menus with each Top 10, fan hubs for every listed show, Watch on platform buttons, image credits, brand-safety filters, My list.

## Ideas for later (not built)
- New-episode alerts by web push or a weekly email ("your shows are back"). Needs a push or email service.
- Weekly "Binge Wrapped" share card from a visitor's list and streak.
- "Which character are you?" fan quizzes per fandom.
- Movies section (needs a movie data source with a licence for ad-supported sites, such as TMDB's commercial plan).
- Written reviews and comments: only with pre-moderation, a toxicity check and a person approving each post.
