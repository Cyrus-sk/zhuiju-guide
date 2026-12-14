# 追剧资源指南 (zhuiju-guide)

A maintained, static navigation site that collects and categorizes
Chinese-language streaming-resource websites, with periodic link-health
checks so visitors can see which entries are currently reachable.

**Live site:** https://cyrus-sk.github.io/zhuiju-guide/

## What it does

- Curates 126 resource entries in a single page
  (no backend, no build step — one static `index.html`).
- Each entry is checked for reachability and marked accordingly:
  reachable / restricted / unreachable / not yet checked.
- Latest check (2026-12-13): 72 reachable, 21 restricted,
  11 unreachable, 22 not yet detected. Resource data as of 2026-12-11.

## Maintenance

- Entries are added, removed, and re-checked on an ongoing basis;
  dead or moved sites are updated or flagged rather than left to rot.
- The site is deployed via GitHub Pages from this repository.

## Attribution

Forked from [laoma528/awesome-zhuiju-free](https://github.com/laoma528/awesome-zhuiju-free),
used under CC BY 4.0 with attribution retained. Curation, link checking,
and site maintenance in this repository are by Cyrus-sk.

## Tech

Plain HTML/CSS/JavaScript, hosted on GitHub Pages.
