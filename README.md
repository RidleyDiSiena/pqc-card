# PQC-Card

Post-quantum PIV card designs and card demos, as one static web page.

**Live: https://ridleydisiena.github.io/pqc-card/**

The page compares candidate designs for adding post-quantum algorithms (ML-DSA, ML-KEM, SLH-DSA and others) to PIV
smart cards: card layouts, key references, command sequences, sizes and timings, contactless behaviour, and an
interactive PQC PIV demo. All measurements are ASN1-PQC-Lab results from a software card; they show lab card
behaviour, not the speed of any real card. Vendor and product figures are inferred estimates and are marked as such
on the page.

The designs are proposals for discussion, not a standard.

## Files

- `index.html`: the page (HTML, CSS and JavaScript in one file).
- `pqc-demo-data.json`, `pqc-contactless-data.json`, `pqc-contactless-a4-data.json`: lab results the page loads.
- `fonts/`: Antonio, Figtree and JetBrains Mono, served locally.

There is no server code, no build step and no analytics, and the page loads nothing from any other site.

## Run it locally

The page fetches its JSON files, so it needs http, not `file://`:

```sh
python3 -m http.server 8000
# then open http://127.0.0.1:8000/
```

## Credits

The standards, papers and software the page builds on are listed in its Credits section. The source tree of
ASN1-PQC-Lab is not published; `pivsim/...` paths on the page record where each result came from.

## Licence

- **Code** (the HTML, CSS and JavaScript): MIT, see [LICENSE](LICENSE).
- **Content** (page text, tables, diagrams and the result data): Creative Commons Attribution 4.0 International, see
  [LICENSE-CONTENT](LICENSE-CONTENT). Credit "PQC-Card by Ridley DiSiena".
- **Fonts** in `fonts/`: SIL Open Font License 1.1, see [LICENSES/](LICENSES/).

## Not for real use

This is a design study. Nothing here is a certified implementation or should protect real credentials.
