# adrianmedina.design

My portfolio, in English and Spanish. I designed it, and built it with Claude Code.

**[Visit the site](https://adrianmedina.design)**

[<img src="assets/img/og.jpg" alt="Adrián Medina, product designer" width="100%">](https://adrianmedina.design)

## Case studies

- [Multi-brand design system](https://adrianmedina.design/work/design-system.html)
- [AI agent workspace](https://adrianmedina.design/work/ai-agent-workspace.html)
- [Forte](https://adrianmedina.design/work/forte.html)
- [Todoo](https://adrianmedina.design/work/todoo.html)

## How it's made

Plain HTML, CSS and JavaScript, with nothing to install or compile. GitHub Pages publishes the files as they are.

```
index.html      Home
about.html      About, experience and toolkit
work/           One page per case study
assets/css/     base (shared), home and page styles
assets/js/      Language switch and interactions
assets/img/     Images, one folder per project
```

Each text is written in both languages, and the page shows the one you choose:

```html
<span data-l="en">View case study</span><span data-l="es">Ver caso de estudio</span>
```

To see it on your computer:

```bash
python3 -m http.server 4321
```

Then open http://localhost:4321.

The design, texts and images are mine. Please don't reuse them as your own portfolio.
