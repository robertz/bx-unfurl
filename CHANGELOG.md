# Changelog

**0.1.0**

- `unfurl()` and `unfurlHtml()`, extracted from dt-next's link previews.
- Open Graph (structured `og:image` / `og:video` / `og:audio`), Twitter cards, canonical, favicon and plain-HTML fallbacks.
- SafeFetch: refuses internal addresses on every redirect hop, caps size, reports 429s with Retry-After.
- Providers: sites read from their own APIs. GitHub repositories, issues and pull requests; YouTube and Vimeo (oEmbed); npm and ForgeBox packages; Mastodon, Bluesky and Reddit posts; Wikipedia articles. `providers` and `endpoints` settings.
- oEmbed discovery: a page's oEmbed author, thumbnail and embed.
- `author`, `publishedAt`, `embed` and `details` in every card.
- `examples/smoke.bxs`: both BIFs end to end against a local server, with no network.
