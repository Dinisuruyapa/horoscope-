# Horoscope Super App 🔮

Sri Lankan Vedic horoscope app — Rasi (D1) & Navamsa (D9) charts, planetary
positions, Vimshottari dasha, 10-year forecast, education / marriage / career /
finance predictions, affliction periods (Sade Sati, Ashtama Shani), and a
downloadable PDF report. Sinhala + English.

Accounts for Sri Lanka's clock changes: 1996-05-25 UTC+6:30, 1996-10-26
UTC+6:00, 2006-04-15 back to UTC+5:30.

## GitHub Pages eke host karana hati (roman Sinhala)

1. GitHub eke aluth repository ekak hadanna (udaa: `horoscope-super-app`).
2. Me zip eke thiyena files tika (index.html, assets folder eka, .nojekyll)
   repository eke **root** ekata upload karanna — "Add file → Upload files".
   README.md ekath upload karanna puluwan, awulak na.
3. Repository eke **Settings → Pages** yanna.
4. "Build and deployment" yata **Source: Deploy from a branch** thoranna,
   Branch: **main**, folder: **/ (root)** thorala **Save** karanna.
5. Winadi 1-2k inna. Site eka me address eken open wenawa:
   `https://<oyage-username>.github.io/horoscope-super-app/`

Note: GitHub version eke saved profiles browser eke localStorage eke save
wenne (server ekak nathi nisa). PDF report download eka wada karanawa.

## Hosting on GitHub Pages (English)

1. Create a new GitHub repository (e.g. `horoscope-super-app`).
2. Upload the files in this zip (`index.html`, the `assets` folder,
   `.nojekyll`, and this README) to the **root** of the repository
   ("Add file → Upload files").
3. Go to **Settings → Pages**.
4. Under "Build and deployment", choose **Source: Deploy from a branch**,
   Branch: **main**, folder: **/ (root)**, then **Save**.
5. Wait 1–2 minutes. Your site will be live at
   `https://<your-username>.github.io/horoscope-super-app/`

Saved profiles are stored in the browser's localStorage (there is no server
on GitHub Pages). The PDF report download works fully.

## About the calculations

Planetary positions use a VSOP87/NOVAS-based astronomical ephemeris
(±1 arcminute) converted to sidereal with the Lahiri ayanamsa. Forecasts are
traditional astrological interpretation, not guaranteed prediction.

---

Developed by Dinisuru Yapa Bandara
