# Renovate reproduction: shorthand `repository.url` in object form

Since next 16.5, `next`'s npm packument has `"repository": { "type": "git", "url": "vercel/next.js" }`. Renovate's npm datasource expands GitHub shorthand only when `repository` is a string, so `next` gets no source URL.

## Current behavior

`next` gets its own PR (`renovate/next-16.x`) without release notes, while `@next/env` lands in `renovate/nextjs-monorepo`: `monorepo:nextjs` (in `config:recommended`) matches by source URL and no longer matches `next`.

## Expected behavior

`vercel/next.js` expands to `https://github.com/vercel/next.js`, as it does for a string `repository`, so both packages share one `renovate/nextjs-monorepo` PR with release notes.

## Link to the Renovate issue or Discussion

https://github.com/renovatebot/renovate/discussions/49031
