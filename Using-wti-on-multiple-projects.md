One use case of the wti gem is to synchronise multiple projects. Usually, you create one project per repository, but sometimes you can have a several projects for the same repository.

In that case we recommend creating one configuration file per project in your repository. As an example, if you have 3 projects named `web`, `iPhone` and `Android`. We would recommend creating:

1. a `.wti` file for the `web` project. The `.wti` file will contain the classic YAML content with the Project API token of the `web` project:

``` yaml
# The Project API Token from Web Translate It
api_key: SECRET

# Optional: locales not to sync with Web Translate It.
# Takes a string, a symbol, or an array of string or symbol.
# More information here: https://github.com/AtelierConvivialite/webtranslateit/wiki
# ignore_locales: :en

# Or if you prefer a list of locales to sync with WebTranslateIt:
# needed_locales: [en, fr, it]

# Optional
# before_pull: "echo 'some unix command'"   # Command executed before pulling files
# after_pull:  "touch tmp/restart.txt"      # Command executed after pulling files
#
# before_push: "echo 'some unix command'"   # Command executed before pushing files
# after_push:  "touch tmp/restart.txt"      # Command executed after pushing files
```

2. a `iphone` file, containing the same configuration file, but with the API of the `iPhone` project

3. a `android` file, containing the same configuration file, but with the API of the `Android` project

When syncing, running these commands will do:

- `wti pull` will pull language files for the `web` project,
- `wti pull -c iphone` will pull language files for the `iPhone` project,
- `wti pull -c android` will pull language files for the `Android` project.