# pklnx.space

Static business-card landing page for the domain `pklnx.space`. Private use only, no
commercial use, no services offered — it names the private services running on the domain
and nothing else.

The site is `index.html` plus the self-hosted webfonts in `fonts/`. No build step.

## Hard constraint: zero external requests

The page loads **nothing** from a third party — no web fonts from Google, no CDNs, no
analytics, no external images. That is what lets it run without a consent banner. In
practice, for every change to this file:

- CSS stays inline in `<style>`; no `@import`, no `<link rel="stylesheet">`
- no JavaScript, no `<script>` tags
- the only fonts loaded come from this origin, out of `fonts/` (see "Typeface")
- graphics only as inline SVG or CSS gradient; the favicon is a `data:` URI so the browser
  never goes looking for `/favicon.ico`
- no build step, no framework

Loading the page issues exactly **three** requests, all to this origin: the HTML and the
two `woff2` files (preloaded from `<head>`). The CI smoke test checks the font list.

The only `http://` in the source is `http://www.w3.org/2000/svg`, the XML namespace of the
favicon SVG. That is an identifier, not a URL that gets fetched.

## Content

The page says very little on purpose:

| Element   | Text                                            |
|-----------|-------------------------------------------------|
| Header    | lockup `pklnx★space`                            |
| Title     | `Infrastructure & cloud engineering.`           |
| Services  | section header `Services` → `hermes` · `Mail server` · `hermes.pklnx.space` |
| Footer    | `pklnx.space`                                   |

The title appears twice in the source: visibly in `<h1 class="title">` and in
`<meta name="description">`. Change both.

The service list names private services on the domain — it is a directory, not an offering.
That distinction is what keeps the page out of § 5 DDG's imprint duty; see "Legal".

## Design

Dark, quiet and restrained, in the pklnx.space brand: a header bar with the logo lockup,
the title, and the service as a list row on a card under a `Services` section header in the
style of the design system's List. The content starts right under the header on every width.

The brand is the [pklnx design system](https://github.com/pklnx/design-system), the
foundation of its release 0.4.0: dark grounds and surfaces, an indigo accent, Inter for
text and IBM Plex Mono for the wordmark and host names. The page takes its look from there
(tokens, type styles, radii, spacing, logo, and the look of the library's Card, List and
AppHeader) and nothing else: no CSS file, no React components, no script — the look is
reproduced in the page's own inline CSS. Copy and tone stay this page's own; the design
system's voice for client-facing business copy does not apply to a private name plate (see
"Legal").

### The logo

The header holds the lockup: the mark (three stacked plates) in front of the wordmark,
`pklnx`, a four-pointed star standing in for the dot, and `space`, in IBM Plex Mono
SemiBold. It is 24 px high, so its letters sit at the AppHeader's brand size. The favicon is
the same plates in white on an indigo tile. Both are the design system's current dark logo
files (`pklnx-lockup-dark.svg`, `pklnx-favicon.svg`), inline SVG paths taken unchanged, so
the logo renders identically before, after and without the webfont. They are coloured
through two CSS classes, `.ink` (`--pklnx-text`) and `.star` (`--pklnx-star`), never with
hardcoded fills. The favicon is inlined as a `data:` URI.

### Tokens

**Dark only:** the page uses the foundation's dark values and has no light theme. Colours,
radii, spacing and sizes live as CSS custom properties in `:root`, under the foundation's
`--pklnx-*` names and dark values, and only the ones the page uses: `--pklnx-ground
#1c1c1e`, `--pklnx-surface #2c2c2e` (the card), `--pklnx-highlight` (row under the
pointer), `--pklnx-separator` (header and footer hairlines), `--pklnx-text #f5f5f7`,
`--pklnx-text-secondary #adadb2`, `--pklnx-accent #9e99f9` (the link), `--pklnx-focus
#9e99f9`, `--pklnx-star #9791f1`, `--pklnx-shadow-card` (none on dark), the radii, the
`space-*` steps, a few sizes and the two `--pklnx-font-*` stacks. Reuse those instead of
hardcoding values; take any further one from the design system's `theme/pklnx.css` (dark
value) rather than inventing it. `--pklnx-star` appears only in the logo (the lockup's plates
and its star). The link takes `--pklnx-accent`.

Contrast (WCAG): text 15.63:1 on the ground, 12.80 on the card, 10.58 on a hovered row;
secondary text (the section header, the role, the footer) 7.61 / 6.24 / 5.16; the accent link 6.79 / 5.56 / 4.60; the focus ring the
same as the accent, against 3:1 needed; the star 6.19 on the ground.

Type follows the foundation's styles: body `pklnx-body`, the title `pklnx-large-title`
(Inter 700, 44 px, 36 px on a phone — the foundation's largest title, no display type), the
section header the List's (`pklnx-footnote` at weight 700 in
`text-secondary`, 6 px above the card, its left edge in line with the row text), the service
row `pklnx-row` in Inter (14.5 px, 16 px on a touch screen, through the foundation's
`--pklnx-row-font-size`) with its role as the second line in `pklnx-footnote`, host and
footer `pklnx-code`. Inter for everything but host names; IBM Plex Mono only for host names
(`hermes.pklnx.space`, `pklnx.space`). The service's name, `hermes`, is a name, not a host,
so it is Inter. The card has the foundation's `radius-xl`, the row
`radius-m`, the List's padding and the `highlight` under the pointer; focus is the
library's 2 px ring in the focus colour, inside the row. The icon is a Carbon icon, filled in
`currentColor`.

Nothing on the page moves.

Earlier drafts (a centred variant, a grid-backdrop one, the JetBrains Mono version with a
blinking caret, the Space Mono version in orange, the Carbon G100 terminal version in IBM
Plex, and the console version with shell prompts and the big wordmark as hero) are no longer in the working tree but remain reachable through the git history.

## Typeface

Two faces from the design system, both served from this origin out of `fonts/` — never from
`fonts.googleapis.com`, which would hand every visitor's IP address to a third party and
cost the site its consent-free operation:

- **Inter** (variable, one latin file for every weight) for language: the title, the
  section header, the service's name and role.
- **IBM Plex Mono** (400) for host names only: the service's host and the footer.

> Inter — Copyright 2016 The Inter Project Authors, <https://github.com/rsms/inter>,
> licensed under the SIL Open Font License 1.1.
>
> IBM Plex Mono — © 2017 IBM Corp., Reserved Font Name "Plex",
> <https://github.com/IBM/plex>, licensed under the SIL Open Font License 1.1.

The licence texts ship with the fonts (`fonts/Inter-OFL.txt` and `fonts/OFL-IBMPlex.txt`,
served under `/fonts/`) because the OFL requires them to travel with the files. Inter is the
design system's `Inter-Latin.woff2` (from `@fontsource-variable/inter` 5.3.0), byte for
byte, ~48 KB; IBM Plex Mono is IBM's own Latin1 split file, unmodified, ~18 KB (the Reserved
Font Name means a subset we made ourselves could not keep the name). About 66 KB for the
page in total. [`fonts/README.md`](fonts/README.md) documents the upstream versions and the
exact commands.

## Deployment

Two options. Both serve the same file.

### Without a container

Drop `index.html` **and the `fonts/` directory** into the document root of any web server.
That is all — but none of the hardening, the headers or the CSP below come with it, and a
missing `fonts/` silently falls back to the system faces.

### As a container

The image is an `nginx:alpine` with `index.html`, `fonts/` and `docker/nginx.conf` baked in — no
build step, no runtime, no dependencies. It serves **HTTP on port 8080 only**; TLS is
handled by the reverse proxy in front. The base image is intentionally unpinned, so every
rebuild picks up the current nginx (mainline) with its security patches. A new minor can
therefore land unannounced — the smoke test below is what catches it. If a build ever needs
to be reproducible, pin the tag in the `Dockerfile` to a minor such as `nginx:1.30-alpine`.

```
docker compose up -d --build
```

Or without compose:

```
docker build -t pklnx-space .
docker run -d --name pklnx-space --read-only --tmpfs /tmp -p 127.0.0.1:8080:8080 pklnx-space
```

Prebuilt images are published on every push to the default branch as
`ghcr.io/pklnx/root:latest` (amd64 and arm64), built by
`.github/workflows/docker.yml`:

```
docker pull ghcr.io/pklnx/root:latest
```

### Keeping the container current

The page changes rarely; nginx and the Alpine packages inside the image do not.
The same workflow therefore also runs **every Monday at 04:00 UTC** and rebuilds
the unchanged commit. The image is pure `COPY` on top of an unpinned
`nginx:alpine`, so that rebuild picks up patches and new minors alike — with the
smoke test in front of it, so a base image that broke something never reaches
the registry. `pull: true` on the build steps is what makes this work at all;
without it Buildx would reuse the cached base layer.

`.github/dependabot.yml` keeps the workflow's own actions from ageing out. It
has no `docker` entry on purpose — an unpinned tag has nothing to bump. GitHub
disables scheduled workflows after 60 days without a commit; the `keepalive` job
in the same workflow re-enables it through the API on every scheduled or manual
run, which resets that clock.

Two things to know when operating this:

- **Roll back to a date tag, not a `sha-` tag.** Images are tagged `latest`,
  `<YYYYMMDD>` and `sha-<commit>`; a scheduled rebuild builds the same commit
  again and overwrites its `sha-` tag with a newer nginx, so only the date tag
  identifies one particular image over time.
- **The rebuild updates the registry, not the server.** Something on the host
  still has to `docker compose pull && docker compose up -d` — a systemd timer,
  an update watcher such as DIUN, or a manual pull. An idle rebuild is
  bit-identical on purpose (`org.opencontainers.image.created` is pinned to the
  commit date), so such a watcher only fires when the base image really moved.

A few decisions that need explaining in operation:

- **Port 8080, not 80.** The container runs as non-root (`USER nginx`), and unprivileged
  processes may not bind ports below 1024. Everything writable (pid, temp files) therefore
  lives under `/tmp`.
- **Bound to `127.0.0.1`.** The container is reachable on the loopback interface only; the
  reverse proxy on the host forwards to it. Without that binding it would sit on the public
  interface and TLS termination could be bypassed.
- **`read_only: true`** in the compose file, with a `tmpfs` for `/tmp`. Nothing else is
  written at runtime — the nginx pid file and all temp paths point below `/tmp`. If that
  ever causes trouble, it is the first line to drop.
- **Health check against `/healthz`.** A separate endpoint keeps health traffic out of the
  page's access log, and the probe stays independent of the caching rule on `/`.
- **No client IPs in the access log.** `docker/nginx.conf` uses a `privacy` log format that
  records everything except `$remote_addr`. The error log is the exception: nginx always
  stamps the client IP into it and offers no way to format that away.

Before publishing, CI checks `index.html` for external subresources (a `<script>`, an
`@import`, a stylesheet/preconnect/dns-prefetch link, an off-origin `<link>`, an absolute
`src=` or `url()`), the same static check as `pklnx/hermes`, and only then builds the image,
starts it with the same `--read-only --tmpfs /tmp` hardening the compose file uses, and
checks that it becomes healthy, runs as `nginx` rather than root, serves `index.html`
byte-for-byte, references exactly the two expected fonts and delivers each byte-for-byte as
`font/woff2` alongside both OFL licence texts, answers `/healthz` with a 200, sends the CSP,
and answers everything else with a 404. It also fails if a Google Fonts host reappears in
`index.html`. Pull requests run the same build and smoke test but push nothing, so a broken
image never reaches the registry.

### Reverse proxy examples

nginx on the host:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host              $host;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Caddy:

```
pklnx.space {
    reverse_proxy 127.0.0.1:8080
}
```

## Content Security Policy

`docker/nginx.conf` sets a CSP that pins down what the page already does:

```
default-src 'none'; style-src 'unsafe-inline'; img-src data:; font-src 'self';
base-uri 'none'; form-action 'none'; frame-ancestors 'none'
```

This is not decoration but the enforcement of the rule at the top: the moment somebody adds
an external resource, the browser blocks it instead of quietly loading it. `style-src
'unsafe-inline'` is required because the CSS sits inline in `<style>`; `img-src data:`
covers the favicon; `font-src 'self'` covers the self-hosted typeface — and is exactly what
a Google Fonts URL would fail against. Scripts are forbidden entirely — inline ones too.

If you extend the page and see a CSP violation in the browser console, you broke the
consent-free operation, you did not misconfigure the CSP.

## Legal

The site carries no Impressum and no privacy policy, and needs neither:

- **§ 5 DDG** binds business telemedia. The page offers nothing, sells nothing and links to
  no offering — the service list points at the domain's own private services — so the
  imprint duty does not apply to it.
- Consent-free operation rests on the zero-external-requests rule above plus the IP-free
  access log in `docker/nginx.conf`, not on a banner.

**If the page ever gains commercial content, a contact form, a service description or links
to offerings, both assumptions collapse** and an Impressum plus a privacy policy become
necessary in the same change.

## License

The site's own code and content are proprietary — see [`LICENSE`](LICENSE). The typefaces in
`fonts/` are not: Inter and IBM Plex Mono are under the SIL Open Font License 1.1
(`fonts/Inter-OFL.txt`, `fonts/OFL-IBMPlex.txt`) and keep their own terms.

Copyright (c) 2026 Patrick Klein, all rights reserved. Nothing else in this repository may
be used, copied, or redistributed without prior written permission.
