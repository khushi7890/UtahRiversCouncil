# The website widget

Not everyone will download an app. The widget offers the same legislator lookup on a web page.

Someone types an address and sees their state senator and representative, with name, party, district, and links to contact them or visit their official page.

## Small on purpose

- It's a single HTML page with plain JavaScript and no framework.
- It can be embedded in an existing site, so URC doesn't have to rebuild anything.
- It needs no account.
- It uses the same [lookup](legislator-lookup.md) as the app, so both give the same answer.

It runs as its own small service, separate from the backend. Either one can be updated without touching the other.
