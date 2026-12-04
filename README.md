# APEX INSIDER

**Beyond the Grid. Inside the Race.**

An independent Formula 1 editorial blog for fans who want to understand the sport beyond the finishing order. The site is built with Astro as a static website; it needs no database, account system, or server adapter.

## Published content

- [Understanding Formula 1: How the Championship Actually Works](/articles/championship/)
- [Why Tire Strategy Can Make or Break a Grand Prix](/articles/tyre-strategy/)
- [What Separates a Good Formula 1 Driver from a Great One?](/articles/driver-craft/)

Article facts are linked to FIA and Formula 1 references at the end of each article. The supporting SVG diagrams are original APEX INSIDER illustrations.

## Run locally

Install Node.js at the version required in `package.json` (currently `>=22.23.4`), then from this folder run:

```sh
npm install
npm run dev
```

Open the local address printed by Astro. The repository instructions request `astro dev --background` when starting the server; manage it with `astro dev status`, `astro dev logs`, and `astro dev stop`.

To make and inspect a production build:

```sh
npm run build
npm run preview
```

Astro writes the finished static site to `dist/`.

## Publish with Netlify

1. Push this project to a GitHub repository.
2. Sign in to Netlify and choose **Add a new site → Import an existing project**. Connect GitHub and select this repository.
3. Confirm the build command is `npm run build` and the publish directory is `dist`, then deploy.
4. Open the generated `*.netlify.app` URL and check the homepage, each article, image/diagram loading, and mobile navigation. A public URL exists only after Netlify reports a successful deploy.

The project is a static Astro site, so no Netlify adapter is needed. See the [Astro Netlify deployment guide](https://docs.astro.build/en/guides/deploy/netlify/).

## Short presentation outline

1. **Introduction:** “APEX INSIDER — Beyond the Grid. Inside the Race.” is an independent Formula 1 explainer blog.
2. **Purpose and audience:** It helps Formula 1 fans, casual viewers and students understand the systems and choices behind race results.
3. **Content highlights:** Show the championship guide, the tyre-strategy explainer and the driver-craft article.
4. **Writing and design:** Explain how headings, short sections, definitions, sources and original diagrams make technical topics easier to follow. Point to the dark editorial palette, red accents and responsive layouts.
5. **Reflection:** Share what you learned about turning specialist information into clear explanations and how research, organization and visual choices support a reader.

Keep the talk brief, show the published site, and use the outline as speaking prompts rather than reading the articles aloud.
