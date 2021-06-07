# Overview

## Repositories/websites Involved
* https://civicrm.io (to be live), https://webform-civicrm.io (currently "live")
  * Where you sign up.
* https://lab.civicrm.org/extensions/{whatever}
* https://github.com/SemperIT/CiviCARROT
  * where the github action scripts live and run
* https://github.com/demeritcowboy/gitlab-github-bridge
  * drupal module, installed at civicrm.io, is the go-between between merge requests and the carrot
* https://github.com/SemperIT/MinkCiviCRMHelpers
  * a collection of useful functions used by the mink tests. It is composer-require'd into the install during the github action script. To develop locally you would probably want to also composer-require it.
  * There is an entry at https://packagist.org/packages/semperit/minkcivicrmhelpers for composer to find it.
* https://lab.civicrm.org/extensions/minkstub
  * sample mink test extension
* civicarrot@gmail.com is used for sending mail from the action scripts
* https://lab.civicrm.org/civicarrot and a corresponding user at civicrm.org
  * This supports the automatic creation of a sample test merge request against someone's repo when requested.
  * This is also where we want issues about the system filed.

## Data Flow

* Start => Merge request to lab.civicrm.org extension
* => triggers webhook configured at that extension (under settings - webhooks)
* => makes a POST to a drupal route /gitlabgithubbridge defined by the drupal module https://github.com/demeritcowboy/gitlab-github-bridge
* => module then makes a call to github api at https://github.com/SemperIT/CiviCARROT which triggers the workflow(s)
* => the workflow script at the end then makes a REST api call back to drupal to a /githubaction endpoint defined by the gitlab-github-bridge module, sending usage stats which the module stores


# More detail

1. Sign up at civicrm.io
   * 'tis a webform within a node
   * todo: what records does this create what else does it do
1. Explain minkstub sample extension
   * two uses:
      * copy four files and change one line to put in your ext key
        * But there's more setup needed as well if you want to run tests locally
      * use standalone as a sample extension
1. Signer-upper adds webhook at lab.civicrm.org in their repo
   * Under Settings - Webhooks.
   * https://civicrm.io/gitlabgithubbridge/{type}, where {type} is `plain`, `mink` or `all`, meaning run just regular tests, mink tests, or trigger both.
   * Secret token is the token received when you signed up for CiviCARROT.
   * Change the trigger to be Merge Request and uncheck Push.
   * Require SSL verification.
1. Make merge request against lab repo
   * currently this is the only way to run it unless you have admin access to carrot github where you can trigger manually
      * editing the MR description or pushing more commits also triggers the carrot
   * future it should also autorun on schedule (weekly?) and pull all the repos and trigger a run
   * Another webform within a node at civicrm.io allows you to fill out a form to autogenerate a sample test. It runs on hook_webform_submission_insert.
1. The merge request webhook POSTs to civicrm.io which is handled by the gitlab-github-bridge which is a drupal module which provides the route.
   * controller runs and does some checks and then uses github api to trigger either mink workflow, vanilla workflow, or both.
      * github api creds are in drupal - the module provides a settings form
      * the api creds come from github.com/settings/tokens when logged into github as semperit, i.e. personal access tokens under developer settings
   * controller creates "ate a carrot" civi activity to record the usage.
   * For the merge request autogeneration form, it's similar just simpler, and calls a different github workflow.
1. Workflow scripts
   * vanilla.yml is for regular unit tests, main.yml is for mink tests
   * create_merge_request.yml creates a sample test merge request against a given repo.
   * They operate on workflow_dispatch events, which admins can run manually in the github UI under actions, or can be triggered by api, which is what the bridge does.
   * The dispatch event has some parameters configured so that it knows what extension to run on and an id for the civi activity so when it communicates back to the bridge the bridge can match up.
   * The gist of the script is it downloads drupal and civi and the extension being tested, and then applies a merge request if requested, and then runs the unit tests. It expects the tests to be under either tests\phpunit\mink for mink tests or tests\phpunit\CRM for regular tests.
   * at end if failure it emails the PR author
   * There are three sets of "secrets" defined at https://github.com/SemperIT/CiviCARROT/settings/secrets/actions (you need to logged in as semperit). This allows you to use things like passwords in scripts but not have it be visible in logs or elsewhere in the repo.
     * The MAIL_XX ones are so that it can send email via gmail. For obvious reasons github doesn't let you run a spambot using the github mail servers, so you need to authenticate to an external mail server. At gmail for civicarrot@gmail.com an app token is defined and that's what's used for the password (as opposed to the main password for the gmail account).
     * The REST_XX ones are for when the script communicates back to the bridge at the end. These match the creds for a drupal user defined at civicrm.io that only has access to the REST endpoint and nothing else.
1. github workflow at the end then posts some stats to civicrm.io/gitlabgithubbridge which is a drupal rest api route/endpoint provided by the gitlab-github-bridge module.
     * The LABCO_API_KEY one is a personal access token for the civicarrot user at https://lab.civicrm.org. The permission "api" supports posting a response back to the merge request at the end. It is also used for autocreating the sample test PR, which also needs the read/write repository permissions because at one point it needs to do a git push to its own fork's branch, which is a git command not an api call.
   * drupal module then updates civi activity with the stats
   * Additional details about the create_merge_request script:
     * It uses a patch to civix to alter the generate:test command to take a template=mink parameter.
     * It pulls a copy of the given repo, then runs the patched civix against it, then creates a fork of the repo under civicarrot, then pushes the branch and makes the merge request against the original repo.
     * The forking is a bit tricky because it's asynchronous, so it has to loop and keep checking if it's done.

# How mink tests work / Anatomy of mink tests for civicrm extensions
1. In drupal unit tests, many features are based on naming conventions and don't seem to be well documented but can be gleaned by step-debugging through a test.
1. For example, while not strictly required, mink_civicrm_helpers contains several useful functions that can be shared across tests. See the README in the repo for more information. It gets loaded by the tests because we declare it in the special `$modules` class variable in our base class, and then it's able to bootstrap the classloading because it can find the trait since it's in the special folder tests/src/Traits. It needs some type of bootstrapping because at the start of tests nothing, including drupal, is even installed yet.
1. Note that for civicrm extensions, this becomes even more important because when your test starts to run the sites/default folder used by drupal unit tests is created randomly fresh each run, so the place where your extension would go (sites/default/files/civicrm/ext) doesn't even exist yet, unlike the web/modules folder for drupal modules. This is the main reason for needing to set DEV_EXTENSION_DIR to point to where your code actually is.
1. So during setup, your extension needs to be installed. The mink_civicrm_helpers module provides a helpful function for this which you can call from setUp().
1. Also for extensions, the bootstrap needs to be slightly different than drupal's test bootstrap because otherwise it can't autoload files within your extension since it only scans drupal modules. The sample test/minkstub provides one which will work if you use the typical folders (Civi, CRM, api) and put your tests under tests/phpunit/Mink. It's recommended to have the test classes live in the Civi namespace, e.g. Civi\Myextension\ATest would be put under tests/phpunit/Mink/Civi/Myextension/ATest.php.
1. TODO ... more ...

# Drupal configuration

1. Install the gitlab-github-bridge.
1. Configure it at admin/config/services/gitlabgithubbridge using creds from github.com/settings/tokens when logged into github as semperit.
1. Install the restui module, and also enable the http basic authentication module.
1. Give drupal admins the Administer REST resource configuration permission.
1. Under admin/config/services/rest enable "Github Actions Usage" and give it method=post, formats=json, authentication=basic auth.
1. Create a role called REST and give it only access to the Github Actions Usage which will now be a new permission.
1. Create a user called e.g. restuser and put it in the REST role.
1. At CiviCARROT, under settings for the repo, under secrets, create repository secrets called REST_USER and REST PASS, which correspond to the restuser you just created.

# Other

1. There is a github webhook at https://github.com/SemperIT/MinkCiviCRMHelpers which tells https://packagist.org/packages/semperit/minkcivicrmhelpers when the repo is updated, so that when the action script or people composer-require it it knows about the latest version.