# Practice lab

Interactive practice benches for the Grade 12 Physics and Chemistry practicals. Set up the apparatus, take readings, fill in the record table and check it. Mistakes are free.

## Screenshots

![Practice Lab home page with cards for the first four physics experiments](screenshots/home.png)

**Salt analysis:** a yellow precipitate in the potassium chromate test.

![Salt analysis bench with a reagent shelf, burner and a test tube holding a yellow precipitate](screenshots/salt-analysis.png)

**Metre bridge:** wire the circuit, then slide the jockey to find the null point.

![Metre bridge bench with a resistance box, battery, galvanometer and magnifier](screenshots/metre-bridge.png)

## Experiments

| Folder | Practical |
|---|---|
| `metre-bridge` | Resistance of a wire |
| `series-law` | Law of combination of resistances in series |
| `half-deflection` | Resistance and figure of merit of a galvanometer |
| `sonometer` | Frequency of the AC mains |
| `convex-lens` | Focal length of a convex lens |
| `prism` | Angle of minimum deviation |
| `liquid-lens` | Refractive index of a liquid |
| `diode` | p-n junction diode characteristics |
| `salt-analysis` | Identify an unknown salt (10 salts, with a 25-minute exam mode) |

## Run it

Open `index.html` in a browser. There is nothing to install or build.

If your browser blocks saved progress on local files, start a small server in this folder and open http://localhost:8000:

```
python -m http.server 8000
```

## How it is made

Plain HTML, CSS and JavaScript. Each experiment is one self-contained `index.html`, with the apparatus drawn in SVG. Fonts load from Google Fonts, so the pages fall back to system fonts when offline.

Built with Claude (Anthropic) from ideas, testing and corrections by the repository owner.

## Note

These are simulations for practice. Follow your own manual and teacher for real lab work, especially with acids and flames.
