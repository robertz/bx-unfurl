# Security

bx-unfurl fetches addresses that strangers supply, so a way around its checks is a way into the network of whoever runs it. Please report these privately.

## Reporting

[Open a private advisory](https://github.com/robertz/bx-unfurl/security/advisories/new) on GitHub. Say which version, what address or page gets through, and what it reaches. Please don't open a public issue or pull request until a fix is released.

## What counts

- `unfurl()` connecting to a loopback, private, link-local or otherwise internal address with `allowPrivateAddresses` off, directly, through a redirect, through a provider or oEmbed endpoint, or by DNS rebinding.
- Request headers (the GitHub token) reaching any host but the first one asked.
- A page that makes the fetch read past `maxBytes`, run past `timeoutSeconds` or follow more than `maxRedirects`.
- A card holding an address that isn't http(s).

The README's [Security](../README.md#security) section says what the module does and doesn't promise; showing a card's images straight from the page's server, for one, is the app's decision.

## Versions

Fixes go into the newest release.
