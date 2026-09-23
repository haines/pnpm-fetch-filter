# `pnpm fetch` does not respect `--filter`

`pnpm fetch` fetches all the packages in the lockfile, not just those required by the ones specified by `--filter`.

```console
$ pnpm --filter=./packages/a fetch
Progress: resolved 7, reused 0, downloaded 7, added 7, done
Packages: +7
+++++++
Done in 170ms using pnpm v12.8.1

$ ls -1 node_modules/.pnpm
is-buffer@1.1.6/
is-even@1.0.0/
is-number@3.0.0/
is-number@6.0.0/
is-odd@0.1.2/
is-odd@3.0.1/
kind-of@3.2.2/
lock.yaml
```

Only `packages/b` depends on `is-odd@3.0.1`, so `fetch` should not have fetched `is-odd@3.0.1` or its dependency `is-number@6.0.0`.
