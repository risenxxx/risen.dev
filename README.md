# risen.dev

One static page: who is writing it, the projects worth a screen each and what
their numbers said, and the engineering behind them. Astro, no framework
runtime, deployed to Cloudflare by GitHub Actions on every push to `master`.

## Running it

```sh
npm install
npm run dev        # http://localhost:4321
npm run build      # static output in dist/
npm run typecheck  # astro check
```

## How it is put together

| Path | What lives there |
| --- | --- |
| `src/pages/index.astro` | The page, section by section |
| `src/components/` | One component per section |
| `src/components/mocks/` | The product previews, rebuilt in HTML and CSS (four on the page, two set aside in `Work.astro`) |
| `src/portrait/source.jpg` | The photograph the hero portrait is cut from |
| `src/components/IconSprite.astro` | Every brand mark, inlined once |
| `src/scripts/motion.ts` | The whole motion system, about a hundred lines |
| `src/styles/` | Tokens, then the primitives more than one section uses |
| `src/ascii/` | The ASCII layer: the portrait that materialises, the object beside the content, the decoded headings |
| `worker/index.ts` | The one piece of server code: the analytics counter's own address, forwarded to Rybbit |

**Product previews are drawn, not captured.** Each one is rebuilt from that
product's own source — Tolkly's widget is its `styles.ts` and its strings in
the order its answer pipeline sends them, Frame Player's control glyphs are the
paths out of `bar-icons.ts`, DeskVolt's rows are the geometry in
`render.rs`, Gift Fight's wheel is its real sector arithmetic. A screenshot
would go stale and would say nothing about how the page itself is built.

**Motion never takes the scroll.** `[data-reveal]` fades a block in when it
first crosses into view; `[data-scene]` animates a custom property from 0 to 1
once while a preview is on screen, and the preview's CSS decides what that
means. The page scrolls at its normal speed and the reader is never held
inside a section: the one thing that reads `scrollY` — the ASCII object, below
— follows the page, it never drives it. Without JavaScript, or under
`prefers-reduced-motion`, everything renders in its finished state.

**The ASCII layer** is `src/ascii/`, and it is the one thing on the page that
is not small, so it is a deferred module: the page's own script imports it
after the first paint, and only where the layout has signed it off — WebGL2
present, motion not reduced. An inline hint asks for the chunk at low priority
as soon as the page knows it will want it, so it travels with the fonts rather
than one round trip behind the script (the build fills its hashed path in).
The page is painted without it and must stand on its own: the portrait's box
carries a 24-cell mosaic of the photograph in its own markup, dimmed under a
grid, as the unresolved state the run will open from; if the layer has not
come after a moment the photograph shows itself, and a layer that arrives
later leaves alone whatever the reader has already seen — a heading on
screen, a photograph let through — and takes only what is still to come. When
it does come, the headings go first, the portrait next and the object last, in
idle time; its shader programs link in the background and a frame before they
are done draws nothing. It does four things. The hero portrait
materialises out of coloured glyphs, every cell on its own clock, the glyphs
halving until each is a pixel of the photograph; a solid, ray-marched in a
shader and set in DM Mono's glyphs on a grid fixed to the screen, lives beside
the content and takes a shape, a colour and a place from each section
(`sections.ts`: a Dyson sphere for the hero, a puzzle piece for the log,
each product its own mark), flying between them and raising a little dust on
the way; the headings decode out of random glyphs as they come into view; and
the stills inside the previews are set as glyphs the pointer uncovers.

The object needs room, and the sections make it under `html.ascii-object`, each
in its own component: Open source gives up its fill, the reference figure's
boxes take the page's surface and its delivery steps keep clear of the right
lane, Tolkly's and Gift Fight's copy wraps round a column the object rides
inside, under Frame Player's and Tuned's previews there is room for it to hang,
and from 1400 px down every project row stacks with a column free down the
right. Below 1000 px there is no room beside the copy, and the object stays
away. The classes are set by the inline script before the first paint, so
nothing reflows when the module lands; the page without them is the page as it
was.

The puzzle piece on the link preview is the same solid as text, produced once
by `src/ascii/export.ts` from the console in dev and pasted into the card.

**The reference figure is panned, not shrunk.** Below a laptop it would have to
come down past the width at which its labels stop being letters, so it keeps its
size and `[data-pan]` gives the overflow the three things that admit it is
there: a fade on whichever side still has figure under it, a bar sized to the
slice on screen, and dragging for a mouse, which has no swipe. The media query
is the guess that holds without JavaScript; once the widths are measured the
classes on the frame are the truth, and the hint fades out the first time it is
obeyed.

**Brand marks** are the single paths from [simple-icons](https://simple-icons.org)
(MIT), inlined as one sprite: no icon font, no request per logo.

**Non-breaking spaces are the character, not `&nbsp;`.** Some copy is rendered
as a text node and some through `set:html`; an entity is only decoded in the
second, so a single convention avoids a literal `&nbsp;` appearing on the page.

**The page leads with a person, not a claim.** The heading names one engineer
before it claims anything, the copy is in the first person, and the mark in the
bar is a name rather than the domain — the domain is already in the address
bar and it says nothing about who wrote this. The work comes straight after it, because
what was built is what a reader came to judge. After the work, where a strip of
four big figures used to sit under the hero, there is a log: what I am on now and what
I have put down, each line dated and linked. Four figures in a row under a hero
is what a pricing page does, and a page about a person should be the one kind of
page that admits time passes. Nothing on the page counts the products either:
the number would be the number with a section here, which is neither the number
built nor the number shipped, and a figure that is wrong in both directions is
worth less than no figure. The figures were not lost — 7.4M is in the log and
again beside the library it belongs to, the years are in the hero sentence.

**The portrait is the only photograph.** Everything else on the page is drawn,
so it earns the one crop rule worth writing down: `scripts/portrait.mjs` takes
the largest 4:5 rectangle out of the square in `src/portrait/`, encodes 300, 380
and 512 in AVIF, WebP and JPEG, and stops at 512 because that is the most detail
the source holds. Nothing is ever scaled up; a 2× screen gets the 512 rather
than a blurred enlargement of it. Replace the source and run `npm run portrait`.

**The link preview** is `src/og/card.html`, rendered to `public/og.png` by
`npm run og` and committed. It is a standalone document rather than a route, so
there is no page whose only purpose is to be screenshotted; the script inlines
the fonts as data URIs because a `file://` page drops a font fetched from a
sibling path. Needs a Chrome on the machine — set `CHROME_PATH` if it is
somewhere unusual.

**The icons** are drawn in `src/favicon/` — the prompt, `~` and the amber
cursor, on a rounded tile for tabs and on an opaque square for a home screen —
and `npm run favicon` writes `favicon.svg`, a 16 + 32 px `favicon.ico` and the
180 px `apple-touch-icon.png` into `public/`, rasterised by Chrome. Committed,
like the link preview.

**The pictures inside the previews** are the stills frameplayer.app uses: the
frame on screen and the hover preview in Frame Player, and the lake under the
Milky Way as DeskVolt's wallpaper. `public/assets/img` holds them already
encoded — AVIF, WebP and JPEG at the widths a 660 px preview can ask for — as
Frame Player's site produced them, so there is no image pipeline here;
`src/components/mocks/Photo.astro` writes the `<picture>` for each.

**`public/sw.js` unregisters a service worker rather than being one.** The
Gatsby blog that used to live here shipped `gatsby-plugin-offline`, whose worker
is still installed in every browser that opened the old site and still answers
navigations from its own cache — a hard reload goes through it, not past it.
Deleting the file was not enough, so the path serves a script that clears every
cache, unregisters itself and reloads open tabs. It stays indefinitely: anyone
who has not visited since the blog is still carrying the old one.

**Monospace is only for strings a machine produced or would parse** — a URL, a
handle, a step code, a label on the figure. English sentences are set in the
body face whatever their size, because monospace on prose is a costume.

**Fonts** are latin-only and self-hosted. Three of them — Instrument Sans,
Martian Mono and DM Mono — set the first screen and are preloaded: the sans for
headings and prose, Martian Mono for everything a terminal would print (paths,
labels, the log, the buttons), DM Mono for the ASCII layer's glyphs only. Rubik
exists only inside the product previews and arrives when they do; Sora and
Public Sans remain only for the link-preview card (`src/og/`).

**Analytics is [Rybbit](https://rybbit.com)**, on the production build only — a
preview or a dev server never reports. It is reached through this domain:
`worker/index.ts` forwards `/s/script.js`, `/s/track` and the site's config to
Rybbit and nothing else, so a blocker's host list has no third party to match.
`run_worker_first` names `/s/*` alone, and every other request is a static file
that never wakes the worker. The visitor's address goes on as `X-Forwarded-For`,
which Rybbit only believes with **First-Party Proxy** on in the site's settings;
the query string is cut to `utm_*` and the referrer to its origin on the way.
The script is fetched after `load`, in idle time, rather than with the `defer`
its snippet asks for: a deferred script runs in order with the page's own
module, and the reveals would wait on it. Outbound links are tracked by the script; on top of that every way
of getting in touch — the address, copying it, the call, a CV, LinkedIn, Telegram — is one
`Contact` event with `via` and `from` (`src/analytics.ts`), so a funnel can end on
any of them; a `mailto:` has no host and would not be counted otherwise. How far a reader gets is a `Section` event with the section's object key
as `id`, sent once a section has held the middle of the screen for a second. When the ASCII
layer gives up — the module never arrives, no WebGL2 context, a shader that will
not link — it is one `Ascii` event with `off` (`load`, `context`, `link`, `error`)
and a `detail` (`src/scripts/off.ts`). Web vitals and the rest are switched on in the site's
settings on Rybbit, not here; its error tracking is off, since it starts after the layer and
would miss exactly these. To keep a browser of your own out of the numbers,
run `localStorage.setItem('disable-rybbit', '1')` on risen.dev once.

## Deploying

`.github/workflows/deploy.yml` builds, type-checks, enforces the JavaScript
budgets (`scripts/budget.mjs`: 7 KB for the page's own script, 48 KB for the
deferred ASCII module, 1.5 KB for the analytics loader on both pages, raw bytes) and then runs `wrangler deploy`. A pull request builds the same way,
uploads a preview version and comments the address on the PR.

### Repository secrets

`Settings → Secrets and variables → Actions → New repository secret`:

| Secret | Where it comes from |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | My Profile → API Tokens → Create Token → **Edit Cloudflare Workers** template |
| `CLOUDFLARE_ACCOUNT_ID` | Workers & Pages → Account details, or the id in any dashboard URL |

The *Edit Cloudflare Workers* template already carries everything the deploy
needs: `Account · Workers Scripts: Edit` to upload, and `Zone · Workers Routes:
Edit` plus `Zone · Zone: Read` for the custom domain. Scope it to this account
and to the `risen.dev` zone.

### On the Cloudflare side

1. `risen.dev` is an active zone on the same account (nameservers pointing at
   Cloudflare).
2. Any DNS record already answering for the apex — the old deployment's `A` or
   `CNAME` — is removed. `"custom_domain": true` makes wrangler create the
   record itself on the first deploy, and it will not fight an existing one.
3. The account has a workers.dev subdomain (Workers & Pages → Subdomain). The
   site is never served from it — `workers_dev` is `false` — but per-version
   preview URLs live under it, and those are what a pull request links to.
4. `www`, if wanted: a proxied placeholder record for `www` plus a redirect rule
   `www.risen.dev/*` → `https://risen.dev/$1` (301). Deliberately not a second
   route here, so there is only ever one address serving the page.

Nothing else needs turning on. The Worker is created by the first successful
deploy; there is no dashboard setup to do beforehand.

To deploy by hand: `wrangler login`, then `npm run deploy`.

## Licence

`LICENSE-website`.
