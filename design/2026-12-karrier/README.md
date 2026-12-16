# Karrier – design (2026-12)

Source: Claude Design canvas „Világítani Fogok – weboldal” (https://claude.ai/artifact/BsPpiAbQMSGM81XT7zepCh), artboards **Karrier** (1440 px) and **Karrier – telefon** (390 px). Both are **final**.

- `Karrier.dc.html`, `KarrierMobile.dc.html`: the artboards as exported. They load the theme's `screen.css` (uploaded copy) and add page styles in `<helmet>`; `/_blob/…` URLs are canvas uploads of the theme's own images.
- Built as `theme/page-karrier.hbs` + the „Karrier” section of `theme/assets/css/screen.css` (scoped to `.page-karrier`; the phone rules are in the ≤1100 / ≤700 px blocks). Tracker: VF-093.
- Content: Ghost page `karrier` (title, excerpt, meta). The two positions (iskolapszichológus, munkaerőpiaci mentor, deadline 2027-01-17) are in the template.
