# Overview

1. Sign up at civicrm.io
   * 'tis a webform
   * todo: what records does this create what else does it do
1. Explain minkstub sample extension
   * two uses:
      * copy two files and change one line to put in your ext key
      * use standalone as a sample extension
1. Signer-upper adds webhook at lab.civicrm.org in their repo
   * todo: more detail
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