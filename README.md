# DisplayLab

A practical field guide to 36 data display patterns, by Miguel Guhlin, Founder/CEO of Nepantla Innovation.

**[Explore DisplayLab](https://mguhlin.github.io/displaylab/)**

Each pattern includes an example, suggested data sources, hosting guidance, and a copy-ready AI prompt. Browse CSS patterns, JavaScript interactions, and charts; individual patterns have shareable links. The comparison-table pattern includes a fictional weighted vendor matrix. Search the full catalog from the main page. New examples include bullet charts, dumbbell plots, diverging bars, and small multiples. The CRAFT section applies Clarify, Resource, Assemble, Fortify, and Transfer to data displays; the Hosting Guide covers district servers, TeacherHive, Noodlet, Kliv, Netlify, GitHub Pages, and Cloudflare.

## DistrictLens

[Open DistrictLens](https://mguhlin.github.io/displaylab/examples/districtlens/) — an editable AI governance vendor comparison with shared criteria, weights, evidence, must-have checks, and exports. The standalone app is in `examples/districtlens/index.html`; it is also linked from the comparison-table pattern. Reviews are saved in the visitor’s browser when storage is available. Export a copy to keep your work elsewhere.

In Preditor’s Markdown mode, paste this raw HTML (without a surrounding code fence):

```html
<iframe
  src="https://mguhlin.github.io/displaylab/examples/districtlens/"
  title="DistrictLens — AI governance vendor comparison"
  width="100%"
  height="1100"
  style="display:block;border:1px solid #d7e2df;border-radius:12px;"
  loading="lazy">
</iframe>
<p><a href="https://mguhlin.github.io/displaylab/examples/districtlens/" target="_blank" rel="noopener">Open DistrictLens in a full window</a></p>
```

The iframe scrolls when its content is taller than the embed. Adjust its height to fit your post. Preditor’s editor preview sandboxes embeds, so saving browser state and downloading exports may be restricted there. Use the full-window link for those actions, and test the published post.

## Run locally

Open `index.html` in a browser, or serve this folder with `python3 -m http.server 8000`. The main page contains its own CSS and JavaScript and needs no build step, package installation, external fonts, or charting libraries. The final library-chart pattern describes using Chart.js or D3; it is a placeholder rather than an imported chart library.

GitHub Pages publishes the root of the `main` branch. Keep `index.html`, `favicon.svg`, `licensing.html`, `assets/`, and `.nojekyll` together when hosting a copy. The introduction illustration in `assets/data-display-illustration.webp` was created with the built-in image generation tool.

## Credits and licenses

Adapted from **Data Display Patterns — A TCEA Field Guide**, © 2026 TCEA, created by Miguel Guhlin. Content is licensed **CC BY-NC-SA 4.0**; source code is licensed **MIT**. DisplayLab changes the name and visual identity, revises prompts and examples, and improves navigation, copying, responsiveness, and keyboard access.

See [licensing and attribution](licensing.html), [NOTICE.md](NOTICE.md), and [LICENSE](LICENSE). The upstream copyright and license notices are retained in those files. The historical source remains in the [original repository](https://github.com/mglearn/tcea/blob/06935e54b5e047078720107a618b9824b02a06dd/ddp/index.html).
