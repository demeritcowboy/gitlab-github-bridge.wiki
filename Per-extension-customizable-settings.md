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