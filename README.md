# Nuclear Imagery Analysis: a randomised imagery-interpretation quiz

A graduate-level classroom exercise in open-source satellite imagery analysis of nuclear forces and facilities. Students enter their name and then work through a randomised set of images: classify the facility, identify numbered features, assess significance and state their confidence. Each round ends with an analyst's answer key explaining what each feature is and how to recognise it.

- 26 sites (silos, mobile ICBM garrisons, SSBN bases and shipyards, bomber and nuclear-sharing bases, enrichment, reactors, assembly and storage, test sites, early-warning radar)
- 3 declassified Cold War frames (CORONA, Cuba 1962) and 5 before/after pairs
- Scale bars for measurement, a theme filter, hints and self-marking
- A copyable student report, plus an optional Google Form submission

## Run it

It is a static site with no build step and no server code. Open `index.html` in a browser, or host it with GitHub Pages:

1. Upload the files to a GitHub repository (keep the `img/` folder).
2. Open **Settings → Pages**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then click **Save**.
3. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Google Form submission (optional)

Students can send their report to the instructor through a Google Form.

1. Create a form with four questions: Name, Course, Score (short answer) and Report (paragraph).
2. Open the three-dot menu and choose **Get pre-filled link**. Type `NAME`, `COURSE`, `SCORE` and `REPORT` into the four answers, click **Get link**, then copy it.
3. Paste the link into `window.FORM_PREFILL="..."` at the top of `data.js`.
4. In the form's **Responses** tab, turn on **Get email notifications for new responses**.

While `FORM_PREFILL` is empty, the Submit button stays hidden.

## Editing rounds

All rounds live in `data.js` in the `window.ROUNDS` array. Each box is `[x, y, width, height, label, what it is, how to identify it]`, measured in pixels on a 1200×800 image unless the round sets `w` and `h`.

## Image credits

- Esri World Imagery and World Imagery Wayback (sources: Esri, Maxar, Earthstar Geographics and the GIS user community). Used for non-commercial education with attribution. Check Esri's terms of use if you plan wider distribution.
- CORONA KH-4 frames of Lop Nur, 8 and 20 October 1964 (NRO/USGS, public domain).
- Cuban Missile Crisis reconnaissance photographs, October–November 1962 (US Department of Defense / JFK Presidential Library, public domain). The original NPIC labels were digitally removed for the exercise.

The answer-key text summarises published open-source analysis (FAS, CNS, CASI, 38 North, IAEA and others). Imagery capture dates vary, and labels that cannot be confirmed from the imagery are marked as such.
