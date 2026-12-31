---
title: Top CSS frameworks <mark>2026–2040</mark>
revised: 2026-12-31
---

<mark>UPD:</mark> Initially percentages were calculated against developers who actively use CSS frameworks (the ~4,890 respondents who answered the frameworks section in the State of CSS).

Now percentages calculated against all total survey participants (~9,000–10,000 developers across the entire State of CSS, many of whom write vanilla CSS, CSS-in-JS, or no frameworks at all).

<mark>UPD 2026-12-31:</mark> Year-end check. No published 2026 State of CSS framework figures were found, so the _2026_ column remains an estimate. Available 2026 reports still put Tailwind at ~51–56% and Bootstrap at ~34%, in line with the estimates below. 2026, 2030 and 2040 forecasts and trends were revised.

| Framework         | 2011           | 2013           | 2014           | 2015           | 2016           | 2017           | 2020           | 2022           | 2025           | 🚥  | _2026_           | _2030_           | _2040_           |
| ----------------- | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- | -------------- | --- | ---------------- | ---------------- | ---------------- |
| Tailwind          | —              | —              | —              | —              | —              | 🚀             | 17%            | 33%            | <big>54</big>% | 🟢  | <big>_55%_</big> | <big>_60%_</big> | <big>_62%_</big> |
| Bootstrap         | 🚀             | <big>20</big>% | <big>30</big>% | <big>36</big>% | <big>42</big>% | <big>52</big>% | <big>65</big>% | <big>54</big>% | 37%            | 🟡  | _34%_            | _24%_            | _14%_            |
| Pico → Blades CSS | —              | —              | —              | —              | —              | —              | 🚀             | 2%             | 9%             | 🟢  | _11%_            | _14%_            | _16%_            |
| Ant Design        | —              | —              | —              | 🚀             | 2%             | 5%             | 8%             | 12%            | 9%             | 🟡  | _9%_             | _8%_             | _6%_             |
| UnoCSS            | —              | —              | —              | —              | —              | —              | —              | 🚀             | 5%             | 🟢  | _6%_             | _8%_             | _10%_            |
| Open Props        | —              | —              | —              | —              | —              | —              | —              | 🚀             | 5%             | 🟢  | _6%_             | _8%_             | _9%_             |
| Bulma             | —              | —              | —              | —              | 🚀             | 9%             | 22%            | 18%            | 6%             | 🔴  | _4%_             | _2%_             | —                |
| Materialize       | —              | —              | 🚀             | 6%             | 11%            | 16%            | 17%            | 12%            | 6%             | 🔴  | _3%_             | _1%_             | —                |
| Foundation        | 🚀             | 9%             | 14%            | 16%            | 18%            | 21%            | 20%            | 12%            | 5%             | 🔴  | _2%_             | _1%_             | —                |
| Semantic UI       | —              | 🚀             | 8%             | 12%            | 15%            | 18%            | 14%            | 10%            | 4%             | 🔴  | _2%_             | _1%_             | —                |
| 960 Grid System   | <big>35</big>% | 11%            | —              | —              | —              | —              | —              | —              | —              | ❌  | —                | —                | —                |
| Blueprint CSS     | 16%            | 4%             | —              | —              | —              | —              | —              | —              | —              | ❌  | —                | —                | —                |

{.striped}

<style>table {
  big { font-weight: bold }
  :is(th, td) {
    vertical-align: middle;
    &:not(:first-child) { text-align: center }
  }
  tbody tr:nth-last-child(-n+6) { opacity: 50% }
  tbody tr:nth-last-child(-n+2) { opacity: 25% }
}</style>

<small>Percentages represent self-reported active developer usage rates calculated against **all total survey participants** based on annual developer surveys. Historical data from 2019–2025 is drawn from the [State of CSS Survey](https://stateofcss.com), supplemented by historical community surveys (e.g., CSS-Tricks, SitePoint) for earlier years (2011–2017); future projections (2026–2040) are estimates based on current trajectories. Percentages do not sum to 100% because developers frequently use multiple solutions simultaneously, while many developers rely purely on native CSS or CSS-in-JS. Survey data reflects active developer adoption and differs from web-wide deployment statistics (e.g., [W3Techs](https://w3techs.com/technologies/details/cl-cssframework)), where legacy systems still maintain a massive footprint.</small>

## Trends

- **Tailwind** 🚀 remains the dominant utility-first standard for new projects. v4 (Rust-based Oxide engine, CSS-first `@theme` config) brought much faster builds, and component layers like daisyUI and Flowbite keep it the default for React/Vue stacks. However, in 2026 Tailwind Labs faced a major revenue drop (resulting in a 75% engineering layoff) due to AI coding tools generating utility styles directly and bypassing documentation/UI template sales. Its share among all web developers is projected to stabilize in the ~55%–62% range as native CSS features absorb styling tasks.
- **Bootstrap** 📉 continues to decline in developer satisfaction/interest, dropping toward ~34% active use, but maintains a massive legacy base (commanding >70% of live web deployments on W3Techs); its v5.3 utility API keeps it relevant for dashboards, templates, and prototypes. The **Bootstrap 6** alpha is a modernization push (Tailwind-style prefix-first responsive utilities like `md:d-none`, native `<dialog>`, no jQuery, ESM-only plugins, higher browser baseline); a stable release could slow the decline, so the 2030 forecast is held at ~24% rather than lowered.
- **Ant Design** 🟡 remains stable in the ~8%–10% range as the premier enterprise React design system and UI component library.
- **Pico → Blades CSS** 📈 emerging as a developer favorite for minimalist, semantic-first, and zero-JS setups (classless approach styling native HTML elements directly). Blades CSS is the new, fully compatible, and actively maintained successor to Pico CSS (which was officially archived and ceased active maintenance after v2.1).
- **UnoCSS** 🚀 and **Open Props** 🚀 gaining dedicated followings among modern frontend developers seeking on-demand atomic compilation and native CSS variable / design token workflows. UnoCSS also absorbed users from the sunset Windi CSS; Open Props is a zero-runtime (~5–8KB) token layer that pairs with native CSS and CSS Modules.
- **Native CSS** 📈 (nesting, container queries, `:has()`, `oklch()`, anchor positioning) keeps absorbing work that once required frameworks, which is the main downward pressure on all framework forecasts through 2040.
- **Bulma**, **Materialize**, **Foundation**, and **Semantic UI** 📉 phasing out of active mainstream usage (dropping below ~4% active developer usage), transitioning into stable/maintenance status for legacy applications.
- **960 Grid System** and **Blueprint CSS** 🛑 completely obsolete, legacy tools from the fixed-width desktop grid era before responsive web design became standard.

## References

- Historical developer adoption and usage rates: [State of CSS Surveys (2019–2025)](https://stateofcss.com)
- Web-wide CSS framework market share statistics: [W3Techs CSS Frameworks Market Share](https://w3techs.com/technologies/details/cl-cssframework)
- Framework release dates:
  - Blueprint CSS: [Christian Montoya (2007)](https://github.com/joshuaclayton/blueprint-css)
  - 960 Grid System: [Nathan Smith (2008)](https://github.com/nathansmith/960-Grid-System)
  - Bootstrap: [Jacob Thornton & Mark Otto (2011)](https://github.com/twbs/bootstrap)
  - Foundation: [ZURB (2011)](https://github.com/foundation/foundation-sites)
  - Semantic UI: [Jack Lukic (2013)](https://github.com/Semantic-Org/Semantic-UI)
  - Materialize: [Alvin Wang (2014)](https://github.com/materializecss/materialize)
  - Ant Design: [Ant Design Team (2015)](https://github.com/ant-design/ant-design)
  - Bulma: [Jeremy Thomas (2016)](https://github.com/jgthms/bulma)
  - Tailwind CSS: [Adam Wathan (2017)](https://github.com/tailwindlabs/tailwindcss)
  - Pico / Blades CSS: [Lucas Larroche (2020)](https://github.com/picocss/pico) / [Anton Staroverov (2026)](https://github.com/open-sveti/blades)
  - UnoCSS: [Anthony Fu (2021)](https://github.com/unocss/unocss)
  - Open Props: [Adam Argyle (2021)](https://github.com/argyleink/open-props)
