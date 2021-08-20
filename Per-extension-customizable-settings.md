In the extension's info.xml, these settings are currently recognized for runs triggered by individual merge requests:

```xml
  <carrot>
    <singlePR>
      <phpversions>
        <version>7.4</version>
        <version>7.3</version>
      </phpversions>
      <civiversions>
        <!-- composer-style version numbers -->
        <version>dev-master</version>
        <version>5.39.x-dev</version>
      </civiversions>
      <cmsversions>
        <!-- composer-style version numbers -->
        <!-- At the moment drupal-only, and only 8.9+ -->
        <!-- This setting may split into two settings - cms and version, although it might be reasonable for the carrot to only support drupal while local testing, which doesn't use these settings anyway, supports anything. At least for the medium term. -->
        <version>~9.1.1</version>
        <version>~8.9.1</version>
      </cmsversions>
    </singlePR>
  </carrot>
```

Note the singlePR element. Typically you would not have that many variations, and maybe we should restrict to only one. But for periodic runs you might want something complex, e.g. weekly runs on a common set and monthly runs on a larger set. The spec for this is not defined yet, but would be at the sibling level to singlePR.

The defaults if you don't specify are:

* phpversions: A single version specified in the settings page at civicrm.io. Will typically be current.
* cmsversions: A single version specified in the settings page at civicrm.io. Will typically be current.
* civiversions: The current release candidate, depending on the time of the run, computed from the master civicrm-core version.xml. E.g. if version.xml is 5.67.alpha1 in master, then the computed value will be 5.66.x-dev.

Awkward:

The schema as-written will do a cross-product, so there isn't a way to say just run "php 7.3 with drupal 9.1 with civi 5.66.x-dev" and "php 7.4 with drupal 9.2 with civi dev-master". It will run all combinations. The problem is that `shivammathur/setup-php` is its own thing that isn't part of the github matrix, so will run each php against the whole matrix, and then for simplicity I made the schema consistent. I could adjust the schema for drupal and civi though, so that at least you could specify individual combos of those, but each combo would still run against all the php's. To cherry-pick which php versions run against which combo I think would require multiple workflow files (ditto if we were to run against multiple mysql versions - sidenote: a number of civi tests would fail against mariadb if we were to offer that, because of only_full_group_by etc, and getting them to pass would either require bypassing calls into civi core, or fixing core which if easy would have been done already).