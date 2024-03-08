### Which value for `--mwUrl`?

`--mwUrl` value is the MediaWiki base URL. It should be considered like an URL prefix on which the [URL paths](https://en.wikipedia.org/wiki/URL#Syntax) (for example `--mwWikiPath` value) will be appended. Usually the `--mwUrl` URL is only composed from the protocol scheme and the domain name (for example `https://en.wikipedia.org`), but if the whole MediaWiki is not available at the root of the host, then you might have to add a path.

## Which value for `--mwWikiPath`?

`--mwWikiPath` value is the MediaWiki wiki base [URL path](https://en.wikipedia.org/wiki/URL#Syntax). This is the Web browser visible path configured to access any article; the article ID being appended directly after. Usually this is just `/wiki/`. You can also put there the [index.php end-point path](https://www.mediawiki.org/wiki/Manual:Index.php). For example, for [Wikipedia in English](https://en.wikipedia.org/), you can indifferently configure `/wiki/` or `/w/index.php`. 