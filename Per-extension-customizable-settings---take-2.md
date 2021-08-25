In the webform-bridge, I've revised the format and decided it should be in its own file not the info.xml file, since that's meaningless for webform, and should be json since that makes it more straightforward to pass on to github workflow dispatch parameters. When I get this sorted out there, I'll probably backport it to this gitlab-github-bridge, and then tackle multiple CMSs (which make no sense for webform).

The module is expecting a file in the `/tests` folder called `civicarrot.json`.

I've introduced some placeholders that can be used in the json that will get replaced as follows:

* **CIVICARROT_CIVI_LATEST**: Whatever the latest released version is, e.g. 5.12.3
* **CIVICARROT_CIVI_RELEASECANDIDATE**: One higher minor version than the latest released version, e.g. 5.13.x-dev
* **CIVICARROT_CIVI_DEV**: Really just an alias for 'dev-master'
* **CIVICARROT_DRUPAL_LATEST**: Whatever the latest released version is, e.g. 9.1.2
* **CIVICARROT_DRUPAL_PRIOR**: Whatever the previous minor version is, e.g. if LATEST is 9.1.2, then this would be ~9.0.1 (where the last digit gets autoadjusted by composer to the latest in the 9.0 series).
* **CIVICARROT_PHP_SENSIBLE**: At the moment this just uses whatever minor version civicrm.io is running on, e.g. if it's 7.4.9, then it would be 7.4, which gets handled by the setup-php plugin in the action and would be the latest 7.4.x. (I originally thought about somehow computing it from the "require" section in drupal and civi's packagist data, but it seemed overkill and more likely to come with something too low or too high.)

The default if you don't have a civicarrot.json is:

```json
{
  "singlePR": {
    "php-versions": ["CIVICARROT_PHP_SENSIBLE"],
    "drupal": ["CIVICARROT_DRUPAL_LATEST"],
    "civicrm": ["CIVICARROT_CIVI_RELEASECANDIDATE"]
  }
}
```

Notes:
* You need to quote placeholders as appropriate.
* The "singlePR" is the only top-level element at the moment. Later there will be periodic cron runs where you can specify the frequency and parameters, separate from runs on individual merge requests.

You mostly have three options for arrangements that will work. It's a little bit restricted because of the way the setup-php plugin works.

1. No "include" or "exclude", which will form a full cross-product matrix. You can mix in placeholders. E.g.

```json
{
  "singlePR": {
    "php-versions": ["CIVICARROT_PHP_SENSIBLE", "8.1"],
    "drupal": ["^8", "CIVICARROT_DRUPAL_PRIOR", "CIVICARROT_DRUPAL_LATEST"],
    "civicrm": ["~5.33", "CIVICARROT_CIVI_RELEASECANDIDATE", "dev-master"]
  }
}
```

2. Use "include", to only run certain combinations. You need to specify each combination fully, and you can't use arrays you can only specify individual versions for each set in the include. E.g.

```json
{
  "singlePR": {
    "include": [
      {
        "php-versions": "CIVICARROT_PHP_SENSIBLE",
        "drupal": "CIVICARROT_DRUPAL_PRIOR",
        "civicrm": "CIVICARROT_CIVI_RELEASECANDIDATE"
      },
      {
        "php-versions": "8.1",
        "drupal": "CIVICARROT_DRUPAL_LATEST",
        "civicrm": "dev-master"
      }
    ]
  }
}
```

3. Use "exclude", where you want an almost full cross-product, but just want to exclude a few combinations. E.g.

```json
{
  "singlePR": {
    "php-versions": ["CIVICARROT_PHP_SENSIBLE", "8.1"],
    "drupal": ["^8", "CIVICARROT_DRUPAL_PRIOR", "CIVICARROT_DRUPAL_LATEST"],
    "civicrm": ["~5.33", "CIVICARROT_CIVI_RELEASECANDIDATE", "dev-master"],
    "exclude":[
      {
        "drupal": "~5.33",
        "civicrm": "CIVICARROT_CIVI_RELEASECANDIDATE"
      },
      {
        "drupal": "^8",
        "civicrm": "dev-master"
      }
    ]
  }
}
```