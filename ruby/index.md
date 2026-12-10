---
title: Ruby, rbenv, Jekyll, Slate Docs
---

Run Ruby projects locally on macOS without breaking system's Ruby:

### Install `rbenv` {#rbenv}

Assuming you already have Homebrew:

```sh
brew install rbenv

# Then list available Ruby versions, and install one:
rbenv install -l
rbenv install 3.2.10

# Set it for current project/folder:
rbenv local 3.2.10
```

Finally, add it to your shell's configuration file so it executes automatically:

```{data-caption=~/.zshrc}
eval "$(rbenv init -)"
```

### [GitHub Pages' Jekyll locally](/jekyll/)

### Slate Docs locally

Assuming you already [installed `rbenv`](#rbenv):

```sh
bundle install
bundle exec middleman build
```

> For the official version of Slate (v2.13.1), the best and most stable Ruby version is Ruby 3.1.
> While older documentation mentions Ruby 2.6 or 2.7, Slate officially dropped support for Ruby 2.5 and added formal support for Ruby 3.1 in its 2022 releases. Newer versions of Ruby (3.2+) can sometimes cause dependency conflicts with Slate's core engine, middleman, specifically regarding the nokogiri gem.

More info: https://github.com/slatedocs/slate/wiki/Using-Slate-Natively#installing-dependencies-on-macos

---

## TODO: Move to https://jekyll.blades.ninja/

All [CSS](https://blades.ninja/css/) and [HTML](https://blades.ninja/html/) blades are available as a Jekyll theme.

<mark>Manually:</mark>

In you `_config.yml`:

```yaml
remote_theme: anyblades/blades@v0.27.0-beta # or latest
plugins:
  - jekyll-remote-theme
```

Living example: https://github.com/anyblades/bladeswitch/blob/main/_config.yml

<mark>Preconfigured:</mark>

[🥷 Bladeswitch Starter ↗ &nbsp;<small style="white-space: nowrap">Jekyll + Pico + Blades</small>](https://github.com/anyblades/bladeswitch)<!--{role=button .outline}-->

---

## Jekyll tricks

### Running GitHub Pages' Jekyll locally

Assuming you already [installed `rbenv`](/random/#rbenv):

1.  ```rb {data-caption=Gemfile}
    source "https://rubygems.org"

    gem "github-pages", group: :jekyll_plugins
    ```

2.  ```sh
    bundle install
    bundle exec jekyll serve
    ```

Living example: https://github.com/anyblades/bladeswitch/blob/main/Gemfile

More info: https://github.com/github/pages-gem#usage, https://jekyllrb.com/docs/installation/macos/

---

Featured by:

- https://jekyll-themes.com/anyblades/blades
