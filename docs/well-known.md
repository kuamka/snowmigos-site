# App-association files

`.well-known/apple-app-site-association` and `.well-known/assetlinks.json` tell
iOS and Android that this site speaks for the Snowmigos app, which is what makes
`https://snowmigos.com/join/?token=…` open the app instead of the browser.

Both are served from the apex over https with no redirect. Apple's CDN and
Google's statement-list fetcher do not follow redirects, so a redirect there
breaks app links silently. Check it with:

```bash
curl -sS -o /dev/null -w '%{http_code} redirects=%{num_redirects}\n' \
  https://snowmigos.com/.well-known/apple-app-site-association
curl -sS -o /dev/null -w '%{http_code} redirects=%{num_redirects}\n' \
  https://snowmigos.com/.well-known/assetlinks.json
```

`redirects=0` is the part that matters.

This file lives in `docs/`, which `_config.yml` excludes from the build. It must
not move back into `.well-known/`: `include: .well-known` makes Jekyll process
everything in there, so a note placed beside the association files is published
as a page and listed in `sitemap.xml`.

## assetlinks.json

Filled in, and Android App Links verify. It carries three SHA-256 fingerprints for
`com.kuamka.snowmigos` — the EAS upload key, the Play App Signing key, and the debug key —
because a link has to open the app whichever of those signed the build the tester has.

```bash
curl -sS https://snowmigos.com/.well-known/assetlinks.json
```

It was deliberately left as an empty list until the real Play App Signing fingerprint
existed, rather than carrying a placeholder: a *wrong* fingerprint makes Google's
statement-list tester report a **valid** statement, which is the kind of output someone ticks
a box on. An empty list reported nothing, which was the truth at the time. Keep that habit if
the file ever has to be emptied again.

When a new signing key is added — a second upload key, a new debug machine — add its
fingerprint to the same array and re-check Google's statement-list tester. Removing one
breaks app links for anyone still on a build it signed, so prefer adding.

The identifiers come from kuamka/snowmigos issue #264 (the rename), where the Play and Apple
IDs are recorded: <https://github.com/kuamka/snowmigos/issues/264>
