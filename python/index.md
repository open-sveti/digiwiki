---
title: Python, uv, Flask
---

### Install `uv`

https://docs.astral.sh/uv/getting-started/installation/#homebrew

```sh
brew install uv
```

### Run `flask` app locally

```sh
uv sync
uv run flask run --debug
```

By default, the server will be available at: http://127.0.0.1:5000/
