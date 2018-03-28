See [Readme](http://github.com/AtelierConvivialite/webtranslateit/blob/master/README.md) for general information.

## Autofetch

Autofetch is a technique to systematically check for an updated language file with Web Translate It for each page requested. This is useful on a staging site for letting the translation team test their translations in context. However this is not recommended on production.

* [[Autofetch with Rails 2.3 or newer]]
* [[Autofetch with Rails older than 2.3]]

## Configuration File

The configuration file is named `.wti` and is located at the root of your project directory.
(If you’re using a version of `wti` prior to 1.8.2.0, the configuration file was named `config/translation.yml`).

Sample file:

``` yaml
# The Project API Token from Web Translate It
api_key: SEKRET

# Locales not to sync with Web Translate It.
# Takes a string, a symbol, or an array of string or symbol.
ignore_locales: :en

before_pull: "echo 'some unix command'"   # Command executed before pulling files
after_pull:  "touch tmp/restart.txt"      # Command executed after pulling files

before_push: "echo 'some unix command'"   # Command executed before pushing files
after_push:  "touch tmp/restart.txt"      # Command executed after pushing files

# Silence SSL errors
# silence_errors: true
```

`ignore_locales` can take a string, a symbol, or an array of string or symbol:

``` yaml
ignore_locales: 'en'
```

``` yaml
ignore_locales: :en
```

``` yaml
ignore_locales: ['en', 'fr']
```

This is **not** a valid array of symbols using ruby 1.9.2 and newer with Psych:

``` yaml
ignore_locales: [:en, :fr]
```

Prefer using:

``` yaml
ignore_locales:
  - :en
  - :fr
```
