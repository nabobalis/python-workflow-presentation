# How I manage Python versions

A talk by Nabil Freij for LMSAL colleagues about Python management.

## Present

[Open the slides on GitHub Pages](https://nabobalis.github.io/python-workflow-presentation/). Use the arrow keys to navigate and **F** for fullscreen. Press **S** for speaker view on the live site or in Quarto preview.

For offline use, open `docs/index.html` in a browser. The file includes the presentation and its assets and can be copied to another machine.

## Edit and build

Edit [slides.qmd](slides.qmd) and render it with Quarto and the bundled dtslides Reveal.js theme. From the repository root:

```bash
quarto preview slides.qmd
quarto render
```

To use the presenter's named environment, run `micromamba run -n quarto quarto render`. Commit the resulting `docs/index.html` alongside source changes to keep the offline copy current.

## Publish

Push to `main` to publish the slides. The [Pages workflow](.github/workflows/pages.yml) installs Quarto 1.11.9, renders the source into `_site/`, and deploys that directory. You can also republish from **Actions → Publish slides to GitHub Pages → Run workflow**.
