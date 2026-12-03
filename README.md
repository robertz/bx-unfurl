# bx-unfurl

Link previews for BoxLang. `unfurl()` fetches a page without letting a pasted link reach your internal network, and returns its Open Graph, Twitter card and plain-HTML metadata as one struct. `unfurlHtml()` does the reading part on HTML you already have.

Sites whose API knows more than their pages say are read from the API instead: GitHub, YouTube, Vimeo, npm, ForgeBox, Mastodon, Bluesky, Reddit and Wikipedia. A page that points at an oEmbed endpoint gets its author, thumbnail and embed code too.

Extracted from dt-next's link previews, minus the parts that belong to an app: no database cache, no image copying. Cache and proxy images however your app does.

Requires BoxLang **1.19+** (Java 21). Ships jsoup in `libs/`.

## Install

```bash
install-bx-module bx-unfurl          # into BoxLang HOME
install-bx-module bx-unfurl --local  # into ./boxlang_modules
box install bx-unfurl                # with CommandBox
```

## Use

```js
card = unfurl( "https://example.com/article" )
card.title        // og:title, twitter:title, or <title>
card.image        // the first image's address, or ""

card = unfurlHtml( html, "https://example.com/article" )
```

### What comes back

| Key | |
|---|---|
| `url` | `og:url`, else the canonical link, else the address read |
| `canonical` | `<link rel="canonical">` |
| `type`, `siteName`, `locale` | `og:type`, `og:site_name`, `og:locale` |
| `title` | `og:title`, `twitter:title`, `<title>` |
| `description` | `og:description`, `twitter:description`, `<meta name="description">` |
| `image` | `images[ 1 ].url`, or `""` |
| `images` | `[ { url, secureUrl, type, width, height, alt } ]` from `og:image` and its properties; falls back to `twitter:image`, then `<link rel="image_src">` |
| `videos` | `[ { url, secureUrl, type, width, height } ]` |
| `audios` | `[ { url, secureUrl, type } ]` |
| `favicon` | `rel="icon"`, else an `apple-touch-icon`, else `""` |
| `twitter` | `{ card, site, creator }` |
| `author` | `{ name, url }`: `<meta name="author">` and `article:author`, or a provider's or oEmbed's |
| `publishedAt` | `article:published_time`, or a provider's date, as the source gives it |
| `oembedUrl` | the page's `<link rel="alternate" type="application/json+oembed">` |
| `embed` | oEmbed's `{ type, html, width, height, providerName, providerUrl, thumbnailUrl, thumbnailWidth, thumbnailHeight }`, or `{}` |
| `details` | a provider's own fields (below), or `{}` |
| `tags` | every `og:`, `twitter:`, `article:`, `book:`, `profile:`, `music:`, `video:` and `fb:` tag, as arrays of values in page order |

Addresses are absolute and http(s), or `""`. An unknown width or height is `0`.

`unfurl()` adds:

| Key | |
|---|---|
| `requestedUrl` | the address you passed |
| `fetchedUrl` | where it ended up after redirects |
| `contentType` | the answer's Content-Type |
| `source` | `page`, `image` (the address was an image, which becomes the card) or the provider's name |

### Providers

Asked in this order; the first that recognizes the address and answers wins. When its API doesn't answer (rate limit, private repository, a server that isn't Mastodon after all), the page is read instead.

| `source` | Addresses | `details` |
|---|---|---|
| `github` | repositories, issues, pull requests | `{ kind: "repo", fullName, description, language, stars, forks, openIssues, pushedAt, archived }` or `{ kind: "issue" \| "pull", repo, number, state, author, comments, createdAt, labels }`, plus `additions`, `deletions`, `changedFiles` for a pull request. `state`: `open`, `closed`, `notPlanned`, `draft`, `merged` |
| `youtube` | `watch?v=`, `youtu.be/`, `/shorts/`, `/live/`, `/embed/` | `{ kind: "video", id }` (YouTube's oEmbed has no description) |
| `vimeo` | `vimeo.com/123`, channels, `player.vimeo.com/video/123` | `{ kind: "video", id, duration }` |
| `npm` | `npmjs.com/package/name`, scoped, `/v/version` | `{ kind: "package", registry: "npm", name, version, description, license, homepage, repository, weeklyDownloads }` (`-1`: unknown) |
| `forgebox` | `forgebox.io/view/slug` | `{ kind: "package", registry: "forgebox", name, title, version, packageType, installs, downloads, hits, homepage, repository }` |
| `bluesky` | `bsky.app/profile/handle/post/rkey` | `{ kind: "post", network: "bluesky", handle, did, likes, reposts, replies, quotes, labelled }` |
| `reddit` | `/r/sub/comments/id`, `redd.it/id` | `{ kind: "post", network: "reddit", subreddit, score, comments, link, nsfw, spoiler }` |
| `wikipedia` | `<lang>.wikipedia.org/wiki/Title`, mobile too | `{ kind: "article", lang, title, shortDescription, pageType }` |
| `mastodon` | `https://server/@user/123` on any server | `{ kind: "post", network: "mastodon", account, replies, boosts, favourites, contentWarning, sensitive }` |

Posts are careful with what they show: a Mastodon post behind a content warning gives the warning as its description and the author's avatar as its image; a Bluesky post labelled adult or graphic, and a Reddit post marked NSFW or spoiler, get no media image.

Reddit refuses or rate-limits many servers that ask without signing in, so its cards fall back to the page more often than the others. The Wikipedia provider uses Wikimedia's `/api/rest_v1/page/summary` endpoint, which Wikimedia lists as the supported route for summaries.

`embed.html` is the provider's own iframe. Rendering it sends your readers' browsers to that provider; use it only if you're happy with that (a click-to-load player keeps it from happening on page load).

### Errors

| Type | |
|---|---|
| `Unfurl.Refused` | not http(s), or the host resolves to an internal address |
| `Unfurl.RateLimited` | HTTP 429; `extendedInfo` holds Retry-After's seconds when it gave a number |
| `Unfurl.FetchError` | anything else: timeouts, 4xx/5xx, too many redirects, a host that doesn't resolve |

### Runnable example

`examples/smoke.bxs` reads a card from HTML, then unfurls a page, a redirect, an image, a page with an oEmbed endpoint and a GitHub repository, all from a server it starts on a free local port, and shows what's refused:

```bash
boxlang examples/smoke.bxs
```

## Settings

In `boxlang.json` under `modules.bxUnfurl.settings`, or per call in `unfurl( url, options )`.

| Setting | Default | |
|---|---|---|
| `userAgent` | `bx-unfurl/<version> (+https://github.com/robertz/bx-unfurl)` | Some sites only serve tags to browser-like agents. |
| `timeoutSeconds` | `8` | Connect and request timeout. |
| `maxBytes` | `1048576` | Reads no more of the page than this. |
| `maxRedirects` | `5` | |
| `allowPrivateAddresses` | `false` | Development and tests only. |
| `providers` | all nine | The providers to ask, by name. `[]` reads every address as a page. |
| `oembed` | `true` | Read a page's oEmbed endpoint when it names one. |
| `endpoints` | the real APIs | `{ github, youtube, vimeo, npm, npmDownloads, forgebox, bluesky, reddit, wikipedia }`. Override one at a time (a GitHub Enterprise server, tests); `wikipedia: ""` means each article's own host. |
| `githubToken` | `""` | 60 calls an hour without one, 5000 with. |

## Security

Every hop of every redirect is checked: loopback, private, link-local (cloud metadata at 169.254.169.254), carrier-grade NAT, benchmarking, reserved, IPv6 unique-local and NAT64-wrapped internal addresses are refused. The check and the connection both use the JVM's DNS cache (30 seconds by default), which is what keeps DNS rebinding out; don't set `sun.net.inetaddr.ttl` to 0.

Request headers (the GitHub token) go to the first hop only, never to wherever it redirects. Providers and oEmbed endpoints are fetched through the same checks as pages.

Because the check resolves the host itself, fetching needs DNS: a server that reaches the internet only through an HTTP proxy, with no DNS of its own, can't fetch anything.

Images are returned as addresses, not fetched. Showing them straight from the page's server tells that server who's reading; copy them to your own storage if that matters.

## Tests

```bash
box install
bash scripts/test.sh
```

Runs the specs twice: plain, and with bx-compat-cfml loaded.

## Dependencies

[jsoup](https://jsoup.org/) 1.23.2 in `libs/`. `scripts/fetch-libs.sh` downloads it from Maven Central and checks its SHA-1.

[bx-jsoup](https://github.com/ortus-boxlang/bx-jsoup) would be the natural dependency, but its `htmlParse()` takes only a string: no base address for relative links, and no bytes to detect a page's charset from. Bundling jsoup keeps both. Worth revisiting if `htmlParse()` grows those arguments.

## License

MIT
