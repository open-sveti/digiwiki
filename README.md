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

## Extremely slim <br><sub style>microservice architecture</sub>

<article class="breakout-item-max" style="font-size: larger; border-top: none; background: none">
<article>

<big>➀ne Starter is built on/for the [Build&nbsp;Awesome&nbsp;(11ty)](//build.awesome.me/) static site generator.</big>

</article>
<div class="grid">
<article>

JS helpers are distributed via the separate, unopinionated [➀ne Plugin](//buildawesome.one/plugin/), so you can use them independently too.

</article><article>

Base templates and CSS styles are provided by the separate, minimalist [Blades&nbsp;CSS](//blades.dev/) framework.

</article>
</div>
<footer>
<p style="writing-mode: vertical-rl; font-size: 500%; font-weight: 50">{</p>

Finally, there is the [➀ne&nbsp;Config](//buildawesome.one/config/) package, integrating all of the above with a [dozen](//github.com/open-sveti/one/blob/main/config/package.json) other essential packages, so that ➀ne Starter itself has no custom JS at all 🌱

</footer>
</article>

---

## Feel the difference

By [literally] hiding inside `.build` subfolder, it declutters the project root for your content:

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
