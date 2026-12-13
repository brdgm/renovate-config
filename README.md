Central Renovate Configuration
======

Central configuration for [Renovate](https://github.com/renovatebot/renovate).

The [default preset](default.json) extends Renovate's recommended configuration and:

- Schedules dependency updates on the 1st and lock file maintenance on the 2nd
  of each month, from midnight to 8am Europe/Berlin time.
- Groups dependency updates, including major updates and pins, into one
  automerging PR; limits the repository to one active Renovate PR and branch.
  Lock file maintenance is also automerged.
- Pins GitHub Actions and reusable workflows to commit digests, except those
  owned by `brdgm`. Existing pins are not removed.
- Requires npm releases to be at least three days old, including transitive
  dependencies during lock file maintenance, and permits root Git dependencies.
- Restricts TypeScript to versions below 7 and ignores `sass` and
  `eslint-plugin-i18n-json`.
- Labels PRs `dependencies`, disables semantic commit messages and dedicated
  Renovate vulnerability-alert PRs, and lets Renovate manage automerging.