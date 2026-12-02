---
permalink: /
eleventyNavigation: { key: Home, order: 1 }
---

<h1>➀ Starter</h1>

<big>One of the [smallest](//buildawesome.one/starters/) and easiest to maintain starters for Build Awesome (11ty)
— perfect for blogs, docs, landing pages, or anything content-driven.</big>

Powered by [Build Awesome ➀ne](//buildawesome.one/) and [Blades CSS](//blades.dev/).

![](https://trendshift.io/api/badge/trendshift/repositories/78215/daily?language=Nunjucks)

---

## Thin client <br><sub style>architecture</sub>

<article class="breakout-item-max" style="font-size: larger; border-top: none; background: none">
<article>

<i class="fa-solid fa-microchip"></i> At its core, **➀ne Starter** is powered by the [Build&nbsp;Awesome&nbsp;(11ty)](//build.awesome.me/) static site generator.

</article>
<div class="grid">
<article>

<i class="fa-solid fa-puzzle-piece"></i> JS helpers are distributed via the separate, unopinionated [➀ne&nbsp;Plugin](//buildawesome.one/plugin/), so they are independent from the Starter.

</article><article>

<i class="fa-solid fa-palette"></i> Base templates and CSS styles are provided by the separate, minimalist [Blades&nbsp;CSS](//blades.dev/) framework.

</article>
</div>
<footer style="display: flex; gap: 1rem">
<big style="font-size: 2em">📦</big>

Finally, there is a single reusable [➀ne&nbsp;Config](//buildawesome.one/config/) package, preconfiguring all of the above with a [dozen](//github.com/open-sveti/one/blob/main/config/package.json) other essential packages.

</footer>
</article>

All of this is maintained by the Community. The only things to take care of by yourself are:

1. [package.json](//github.com/open-sveti/one-starter/blob/main/.build/package.json) with your site metadata,
2. [default.njk](//github.com/open-sveti/one-starter/blob/main/.build/_includes/default.njk) layout and [styles.css](//github.com/open-sveti/one-starter/blob/main/.build/_public/styles.css),
3. and [of course] your [content](//github.com/search?q=repo%3Aopen-sveti%2Fone-starter++language%3Amd&type=code).

<mark>That's it!</mark> No JS config, no JS helpers, no CLI scripts, no base templates and no base styles to maintain.

Such a "thin client" architecture makes **➀ Starter** one of the smallest and easiest to maintain templates for Build Awesome (11ty) [ever created](//buildawesome.one/starters/).

---

## <sup style>~~Merging~~<br></sup> Getting updates <br><sub style>has never been easier</sub>

```sh
cd .build/
npm up --save
```

➀ne Config package automatically tracks ➀ne Plugin, ➀ne CLI, Blades CSS, and a dozen other packages.

---

## Content-first <br><sub style>by design</sub>

By [literally] hiding inside the `.build` subfolder, it declutters the project root for your content. Feel the difference:

<table class="borderless">
<tr><th>

https://github.com/open-sveti/one-starter

</th><th><p>vs.</p></th><th>

https://github.com/11ty/eleventy-base-blog

</th></tr>
<tr><td><!-- $ tree -L 1 -a -F --dirsfirst -I '.git' --noreport | pbcopy -->

```treeview
├── .build/
├── .github/
├── blog/
├── media/
├── LICENSE.md
└── README.md
```

</td><td></td><td>

```treeview
├── .github/
├── _config/
├── _data/
├── _includes/
├── content/
├── css/
├── public/
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .nojekyll
├── .nvmrc
├── LICENSE
├── README.md
├── eleventy.config.js
├── netlify.toml
├── package-lock.json
├── package.json
└── vercel.json
```

</td></tr></table>

---

## Features included <br><sub style>out of the box</sub>

<big>

- [Blog](//starter.buildawesome.one/blog/)
- [CMS](//starter.buildawesome.one/admin/)
- [Feed](//starter.buildawesome.one/feed.xml)
- [Sitemap](//starter.buildawesome.one/sitemap.xml)

<!--{.columns}-->

</big>

---

## Local development <br><sub style>as simple as</sub>

```sh
cd .build/
npm install    # dependencies
npm start      # development
npm run stage  # serve production version locally
               # ready to deploy! 🚀
```

---

## <sup style>Deploy options</sup>

- ### GitHub Pages

  [![](https://github.com/open-sveti/one-starter/actions/workflows/pages.yml/badge.svg)](https://open-sveti.github.io/one-starter/)
  1. Go to [one-starter](https://github.com/open-sveti/one-starter) repo  
     and click **Use this template > New**.
  2. Give it a name and **Create**.
  3. Go to **Settings > Pages**  
     and set **Source: GitHub Actions**.
  4. Go to **Actions** and find  
     **Deploy to GitHub Pages** workflow.
  5. Run it for the `main` branch.
  6. _Done!_ <!--{style="--list-marker:'✔ '"}-->

- ### Netlify

  [![](https://api.netlify.com/api/v1/badges/346efcff-c92c-4f1c-bf3c-047049fc6a8c/deploy-status)](https://one-starter.netlify.app/)
  1. [![](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/open-sveti/one-starter&base=.build/)
  2. **Connect to GitHub** or GitLab.
  3. **Save & Deploy**.
  4. _Done!_ <!--{style="--list-marker:'✔ '"}-->

<!--{.unlist .grid}-->

---

## [Live demo](https://www.youtube.com/watch?v=e3FcrEE7stc&t=1786s) <br><sub style>from Sveltia CMS Launch Party</sub>

<iframe class="breakout-item-max opt" height="400" src="https://www.youtube-nocookie.com/embed/e3FcrEE7stc?si=io4GQe8g3Voo7QMZ&amp;start=1786" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

https://github.com/open-sveti/one-starter

// A [Sveti Foundation](//sveti.foundation/) project ✨
