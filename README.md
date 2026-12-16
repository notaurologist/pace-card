# Pace Card

Target erg splits from your test results. Enter a test (1k, 2k, 6k, 20 min, 30 min or custom), then set a target as a **percentage of that test's power** or as **your 2k split plus seconds**. The page shows the split to hold, the watts, and the training zone (UT2 to AN) with stroke rate, heart rate and sample sessions.

Tap **Piece** under the target, pick **Time** or **Distance** and enter a piece to see how far you'll row in that time, or how long that distance takes, at the target split. Digits fill in from the right, like on the PM5: type 6, 0, 0, 0 for 60:00, or 5, 0, 0, 0 for 5,000 m. The buttons under the box fill in common pieces. The piece doesn't change the target.

It's a static site with no build step and no backend. Tests are saved in each rower's own browser (`localStorage`) and never leave the device. If the saved copy can't be read, the page starts fresh, keeps the damaged copy under a separate key and says so, rather than silently stopping saving. Safari clears that storage for sites not visited in 7 days, so on iPhone, add Pace Card to the home screen (the web app manifest makes it open as a standalone app). A service worker keeps the page working without a signal.

## How the numbers are worked out

| What | How |
|---|---|
| Split | test time ÷ distance × 500 |
| Watts | Concept2 formula: 2.80 ÷ (split / 500)³ |
| % target | that percentage of the test's watts, converted back to a split |
| +seconds target | 2k split + seconds |
| 2k used for zones and +seconds | the most recent saved 2k by date rowed; with no 2k saved, an estimate from the selected test using Paul's Law (+5 s/500m per doubling of distance), marked "est." |
| Zones | 2k split + UT2 20–30 s, UT1 12–18 s, AT 5–10 s, TR −2 to +2 s, AN 5 s or more under, from [ErgManiac's zone guide](https://ergmaniac.com/blog/indoor-rowing-training-zones-explained) |
| Heart rate | % of the max HR you type in: UT2 55–70, UT1 70–80, AT 80–85, TR 85–95, AN 95 and up. No max HR is estimated from age |
| Stroke rate | UT2 18–20, UT1 20–24, AT 24–28, TR 28–32, AN 32–38 |

All of this lives in [`public/pace.js`](public/pace.js), with tests in [`test/pace.test.js`](test/pace.test.js).

## Sources and how far to trust them

| Formula | Source | Strength | Range |
|---|---|---|---|
| Watts | Concept2's own formula for the PM5 | Strong: it is what the monitor computes | Any split |
| 2k estimate (Paul's Law) | A rule of thumb from a 2004 rec.sport.rowing thread ([thread](https://groups.google.com/g/rec.sport.rowing/c/dSgcYO5yyps)) | Weak: no published validation or error | Meant for tests near 2k (the presets, 1k to 30 min). Treat it as several seconds per 500 m either way, more the further the test is from 2k. A saved 2k always beats it |
| Pace zones | [ErgManiac's zone guide](https://ergmaniac.com/blog/indoor-rowing-training-zones-explained), a coaching site that cites nothing | Weak alone; British Rowing's GB Rowing Team Training Matrix ([archived PDF](https://web.archive.org/web/20260415122214/https://plus.britishrowing.org/wp-content/uploads/2023/01/GBRowingTeam_TrainingMatrix.pdf)) agrees within about 2 s | Rowers with a recent 2k or a test near 2k |
| Heart-rate bands | % of max HR, as Concept2 ([heart-rate training](https://www.concept2.com/blog/heart-rate-training-with-your-concept2-erg)) and World Rowing's coach handbook use | Population averages | Rough guide only: the first lactate threshold falls anywhere from about 60 to 90 % of max HR between people (Iannetta et al. 2020, Med Sci Sports Exerc 52:466). A measured max HR matters more than the band |
| Stroke rates | ErgManiac; British Rowing's matrix gives UT2 18–19, UT1 19–23, AT 24–28, TR 28–36 | Weak to moderate | Guide, not a rule |

Pace Card gives no medical advice. Anyone with a heart or other health concern should talk to a doctor before hard training.

## Coach links

Add a target to the URL and every rower sees their own split for it:

- `/?pct=65&test=2k`: 65% of each rower's 2k power
- `/?pct=70&test=20min`: 70% of each rower's 20-minute test power
- `/?sec=18`: 2k + 18 seconds

`test` can be `1k`, `2k`, `6k`, `20min` or `30min`. If a rower hasn't saved that test, the page asks them to add it. The **Copy link to this target** button builds these links.

## Develop

Needs Node 20 or later.

```bash
npm test
```

```bash
npm run dev
```

`npm run dev` serves `public/` at http://localhost:5173.

GitHub Actions runs `npm test` on every pull request and push to `main` (`.github/workflows/test.yml`). Vercel deploys with no build step, so that run is the only check before a deploy.

## Deploy on Vercel

Import the repo in Vercel. `vercel.json` sets the output directory to `public`, and there is no build command. Every push to `main` deploys.

Pace Card is not affiliated with Concept2 or ErgManiac.
