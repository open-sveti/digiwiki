---
title: Liquid (templating language)
---

Official docs:

- https://shopify.github.io/liquid/basics/introduction/
- https://shopify.github.io/liquid/#filters-section

## Syntax highlighting & auto-formatting {#liquid-vscode}

1. Simply install `Shopify.theme-check-vscode` = https://shopify.dev/docs/storefronts/themes/tools/shopify-liquid-vscode

That's it! Thanks to Shopify, you do not need to install Prettier separately to format your Liquid code.

The `Shopify.theme-check-vscode` extension comes bundled with its own instance of the Prettier Liquid plugin, so it works completely out of the box.

### Beware: False Positives <small>in `.liquid`</small>

- https://liquidjs.com/tutorials/truthy-and-falsy.html

- https://www.11ty.dev/docs/languages/liquid/#java-script-truthiness-in-liquid

❌ Wrong:

```liquid

{% if my_string %} This will always show if the string exists, even if empty. {% endif %}

```

✅ Right (Checking for content):

```liquid

{% if my_string != blank %} This only shows if there is actual text. {% endif %}

```

✅ Right (Checking arrays/strings by size):

```liquid

{% if my_array.size > 0 %} This ensures the list isn't empty. {% endif %}

```

---

## Tricks

### Create array

```liquid {data-caption=.liquid}

{% capture _new_array %}

1

2

3

{% endcapture %}

{% assign _new_array = _new_array | strip | split: '\n' %}

```
