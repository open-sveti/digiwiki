---
title: Terminal shell (CLI)
---

### Find all symlinks 

```sh
find . -type l -ls

# excluding folder:
find . -not -path '*/node_modules/*' -type l -ls
```

### Check HTTP headers with `curl`

```sh
curl --head HTTP_URL

# or simply:
curl -I HTTP_URL
```

The `-I` flag (shorthand for `--head`) fetches only the HTTP headers from a server. This is the fastest way to inspect status codes, content types, and server metadata without downloading the actual page content.

### Safely remove current dir (if it's empty)
```sh
rmdir "$(pwd)" && cd ..
```
