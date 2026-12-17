# univ-sanfran-events
# test

[![CircleCI](https://circleci.com/gh/rjbain/univ-sanfran-events.svg?style=shield)](https://circleci.com/gh/rjbain/univ-sanfran-events)
[![Dashboard univ-sanfran-events](https://img.shields.io/badge/dashboard-univ_sanfran_events-yellow.svg)](https://dashboard.pantheon.io/sites/d8c86372-c3fa-4cf6-b193-d825aac21a9f#dev/code)
[![Dev Site univ-sanfran-events](https://img.shields.io/badge/site-univ_sanfran_events-blue.svg)](http://dev-univ-sanfran-events.pantheonsite.io/)

## Rehearse the Drupal 11 upgrade on Pantheon

Prepare the target database while it is still attached to the Drupal 10 code.
Use a backed-up multidev copy. Run the following where the Drupal 10 code
and its database connection are available. Pass the Drupal 11 checkout's
configuration directory on the same machine.

```sh
/path/to/drupal11/.ci/deploy/pantheon/prepare-drupal11 \
  /path/to/drupal10 /path/to/drupal11/config
```

This switches the Full HTML editor to CKEditor 5, switches the admin theme to
Claro, and uninstalls the legacy extensions, including core Tour, on Drupal 10.
The script stops if an additional CKEditor 4 editor needs migration. After
preparation succeeds, deploy the Drupal 11 code to that same prepared database.
Run database updates before importing the complete branch configuration.

If a Drupal 11 multidev already failed during config import with
`The "tour" entity type does not exist`, rehearse again from a Drupal 10 backup
and prepare that copy first. Removing individual Tour configuration records at
the Drupal 11 import step skips the remaining extension and editor preparation.
