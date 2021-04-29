# Overview

## Data Flow

* Start => Merge request to lab.civicrm.org extension
* => triggers webhook configured at that extension (under settings - webhooks)
* => makes a POST to a drupal route /gitlabgithubbridge defined by the drupal module https://github.com/demeritcowboy/gitlab-github-bridge
* => module then makes a call to github api at https://github.com/SemperIT/CiviCARROT which triggers the workflow(s)
* => the workflow script at the end then makes a REST api call back to drupal to a /githubaction endpoint defined by the gitlab-github-bridge module, sending usage stats which the module stores

## Other Repositories Involved

* https://lab.civicrm.org/extensions/minkstub - sample mink test extension
* https://github.com/SemperIT/MinkCiviCRMHelpers - a collection of useful functions used by the mink tests. It is composer-require'd into the install during the github action script. To develop locally you would probably want to also composer-require it.
  * There is an entry at https://packagist.org/packages/semperit/minkcivicrmhelpers for composer to find it.


# More detail

1. Sign up at civicrm.io
   * 'tis a webform
   * todo: what records does this create what else does it do
1. Explain minkstub sample extension
   * two uses:
      * copy two files and change one line to put in your ext key
      * use standalone as a sample extension
1. Signer-upper adds webhook at lab.civicrm.org in their repo
   * Under Settings - Webhooks.
   * https://civicrm.io/gitlabgithubbridge/{type}, where {type} is `plain`, `mink` or `all`, meaning run just regular tests, mink tests, or trigger both.
   * Secret token is the token received when you signed up for CiviCARROT.
   * Change the trigger to be Merge Request and uncheck Push.
   * Require SSL verification.
1. Make merge request against lab repo
   * currently this is the only way to run it unless you have admin access to carrot github where you can trigger manually
   * future it should also autorun on schedule (weekly?) and pull all the repos and trigger a run
1. The merge request webhook POSTs to civicrm.io which is handled by the gitlab-github-bridge which is a drupal module which provides the route.
   * controller runs and does some checks and then uses github api to trigger either mink workflow, vanilla workflow, or both.
      * github api creds are in drupal - the module provides a settings form - todo explain where this is at github
   * controller creates "ate a carrot" civi activity to record the usage.
1. todo: detail about workflow
   * explain "secrets"
   * at end if failure it emails the PR author
1. github workflow at the end then posts some stats to civicrm.io endpoint which is a drupal rest api route/endpoint provided by the gitlab-github-bridge module.
   * drupal module then updates civi activity with the stats

# How mink tests work / Anatomy of mink tests for civicrm extensions
1. TODO
1. Explain mink_civicrm_helpers

# Other

1. There is a github webhook at https://github.com/SemperIT/MinkCiviCRMHelpers which tells https://packagist.org/packages/semperit/minkcivicrmhelpers when the repo is updated, so that when people composer-require it it knows about the latest version.