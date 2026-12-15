# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Lakshmikanth Nageswar's personal academic website, built with Jekyll and hosted on GitHub Pages. There is no test suite, linter, or JS build step. The content comes from the CV in `docs/Lakshmikanth_Nageswar_CV.pdf`.

**The site address must stay `https://lakshmikanth-nageswar.github.io`**, because that is the "Personal Website" link in the CV. It comes from the repo name (`lakshmikanth-nageswar/lakshmikanth-nageswar.github.io`) and from `url:` in `_config.yml`. Do not add a `CNAME` file or change `url:`.

## Commands

Ruby is not installed locally. Build or preview with Docker, using the `Gemfile` (gitignored; it pins the `github-pages` gem so the build matches GitHub's):

```bash
# build into _site/
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -e BUNDLE_PATH=/gems -v ~/.cache/jekyll-gems:/gems \
  -v "$PWD":/site -w /site ruby:3.3 bash -c "bundle install --quiet && bundle exec jekyll build"
# live preview at http://localhost:4000: same command, add `-p 4000:4000` and use
#   bundle exec jekyll serve --host 0.0.0.0
```

Deploy by pushing to `master`. GitHub Pages builds from source. `_site/` is gitignored build output, so never edit or commit it.

## Architecture

- **`index.html` is the whole homepage**, written as hand-maintained static HTML with no Liquid loops. It has these sections, in this order: About, News, Research Experience (IISc, then two Master's thesis projects: Mars VIO, which continues as a collaboration aimed at publication, and radar-inertial odometry), Research Internships, Publications & Manuscripts, Competitions & Course Projects, Teaching & Leadership, Honors. The bio names every advisor and collaborator (Ravi Prakash, Sandeep Saha, Dario Pisanti, Georgios Georgakis, Abhinav Valada, K. Madhava Krishna), followed by one short sentence of broad interests (not presented as current focus): robots aware of the limits of what they know. Project details stay in the sections below. Do not mention class rank or JEE rank anywhere. Manuscripts that are in preparation or under review must not name their target venue: write "a top robotics journal" or "a top robotics conference" (not RA-L or ICRA). Links follow the template style `[<a href="...">Slides</a>]`. Every paper has a PDF link: the two journal manuscripts (DemoGLUE, uSTEPS) show plain `[PDF coming soon]` text, and the others link to `docs/papers/<name>.pdf`. All three (`spatio_relational_reasoning_vlm.pdf`, `chorus.pdf`, `operator_aware_inversion.pdf`) are real, de-anonymized preprints. The AAAI one is built from the Overleaf source with `\usepackage[preprint]{aaai2027}` (not `[submission]`) and no `\linenumbers`. The CHORUS one carries the IEEE "submitted to the IEEE for possible publication" footnote. To publish or update a preprint, overwrite the file with the same name and the link keeps working. The radar-inertial odometry thesis entry links its paper at `docs/reports/rio_reloc_report.pdf` (RIO-ReLoC, de-anonymized: Lakshmikanth Nageswar and Sandeep Saha, IIT Kharagpur). Planned link (file not added yet): `docs/reports/masters_thesis.pdf`.
- **Preprint rules, checked before any PDF goes in `docs/`:**
  - Never post a review copy that carries a "for review only / do not distribute" notice (the AAAI anonymous-submission template has one). Use the camera-ready, or a preprint build without that notice.
  - Check the PDF's metadata (`pdfinfo`): Author must not be "Anonymous", and Subject must not claim main-conference proceedings for a workshop paper.
  - ICRA (IEEE) papers: ICRA 2027 review is double-anonymous (RAS rules), but arXiv/personal-site preprints are allowed. While under review: the preprint carries the IEEE notice "This work has been submitted to the IEEE for possible publication. Copyright may be transferred without notice, after which this version may no longer be accessible.", and neither the site nor the PDF names ICRA. Once accepted: replace the preprint with the accepted (author's final) version and add `© 20XX IEEE. Personal use of this material is permitted. ...` on the first page. Once published: add the DOI link. Never post the IEEE Xplore PDF itself. To add or change an entry, copy an existing `<tr class="entry">` block.
- **Entry pictures:** each entry's left cell holds either a `<div class="media-placeholder">` (no picture yet; hidden on phones) or a `<div class="media">` containing an `<img>` or a looping `<video autoplay loop muted playsinline>`. Files live in `images/{research,publications,projects}/`, and the exact snippets are in the comment at the top of `index.html`. **Never commit raw GIFs**, because they are 5–10x larger. Convert them to MP4 plus a poster frame using the system ffmpeg (`/usr/bin/ffmpeg`; the anaconda one has no libx264):
  ```bash
  /usr/bin/ffmpeg -i in.gif -vf "scale='min(800,iw)':-2:flags=lanczos,format=yuv420p" -c:v libx264 -preset slow -crf 26 -movflags +faststart -an out.mp4
  /usr/bin/ffmpeg -ss 2 -i out.mp4 -frames:v 1 -q:v 4 out.jpg   # poster
  ```
- **Entries without a figure show an institution logo** (IISc Research Associate entry, internships, and some IIT Kharagpur projects for now): `<div class="media logo-card"><img src="images/logos/...">`. Logos are transparent PNGs: their white background was keyed out, so they blend into the page and the card has no background. The logos came from Wikimedia: the Freiburg wordmark from Commons (CC BY-SA 4.0), and the IIIT Hyderabad, IIT Kharagpur and IISc logos from the English Wikipedia file pages.
- **`_layouts/page.html`** is the only layout. It contains the `{% seo %}` tag (title, canonical URL and OG tags come from `_config.yml`), the favicons in `images/favicon/`, and the navbar (Home, CV).
- **Styling:** everything is in the root `style.scss`, compiled to `/style.css`. Homepage-specific rules are under the `HOMEPAGE` comment block. There is also a global `ul` reset that removes bullets, which is why bulleted lists use `ul.plain-list`.
- **Email** is never written as plain text in the HTML. The visible line uses `[at]`/`[dot]`, and the "Email" link builds its `mailto:` in JS at click time. Keep it that way.
- There is no blog/notes section and no analytics. Both were removed from the original template on purpose.
