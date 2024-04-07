## Command line options

### Which value for `--mwUrl`?

`--mwUrl` value is the MediaWiki base URL. It should be considered like an URL prefix on which the [URL paths](https://en.wikipedia.org/wiki/URL#Syntax) (for example `--mwWikiPath` value) will be appended. Usually the `--mwUrl` URL is only composed from the protocol scheme and the domain name (for example `https://en.wikipedia.org`), but if the whole MediaWiki is not available at the root of the host, then you might have to add a path. You can observe the Mediawiki base URL just by loading the main page of the remote MediaWiki instance, but it's also given on the `Special:Version` page, here for example on [Wikipedia in English](https://en.wikipedia.org/wiki/Special:Version#mw-version-entrypoints).

## Which value for `--mwWikiPath`?

`--mwWikiPath` value is the MediaWiki wiki base [URL path](https://en.wikipedia.org/wiki/URL#Syntax). This is the Web browser visible path configured to access any article; the article ID being appended directly after. Usually this is just `/wiki/`. You can also put there the [index.php end-point path](https://www.mediawiki.org/wiki/Manual:Index.php). For example, for [Wikipedia in English](https://en.wikipedia.org/), you can indifferently configure `/wiki/` or `/w/index.php`. You can observe the Mediawiki base URL just by loading the main page of the remote MediaWiki instance, but it's also given on the `Special:Version` page, here for example on [Wikipedia in English](https://en.wikipedia.org/wiki/Special:Version#mw-version-entrypoints).

## Which value for `--mwActionApiPath`?

`--mwActionApiPath` value is the [MediaWiki "tradition" API](https://www.mediawiki.org/wiki/Manual:Api.php) [path](https://en.wikipedia.org/wiki/URL#Syntax). Usually the path value here is very similar to the one of `--mwModulePath` as `api.php` is positioned just beside `load.php`. You can find it by loading the `Special:Version` page. For example for [Wikipedia in English](https://en.wikipedia.org/), this is `/w/api.php` and you can see it [here](https://en.wikipedia.org/wiki/Special:Version#mw-version-entrypoints).

## Which value for `--mwModulePath`?

`--mwModulePath` value is the [MediaWiki module load](https://www.mediawiki.org/wiki/Manual:Load.php) [path](https://en.wikipedia.org/wiki/URL#Syntax). Usually the path value here is very similar to the one of `--mwActionApiPath` as `load.php` is positioned just beside `api.php`. You can find it by loading the `Special:Version` page. For example for [Wikipedia in English](https://en.wikipedia.org/), this is `/w/load.php` and you can see it [here](https://en.wikipedia.org/wiki/Special:Version#mw-version-entrypoints).

## Which value for `--mwRestApiPath`?
`--mwRestApiPath` value is the [MediaWiki REST API](https://www.mediawiki.org/wiki/API:REST_API) [URL path](https://en.wikipedia.org/wiki/URL#Syntax). Usually the path value here is very similar to the one of `--mwActionApiPath` as `rest.php` is positioned just beside `api.php`.
You can find it by loading the `Special:Version` page. For example for [Wikipedia in English](https://en.wikipedia.org/), this is `/w/load.php` and you can see it [here](https://en.wikipedia.org/wiki/Special:Version#mw-version-entrypoints).


