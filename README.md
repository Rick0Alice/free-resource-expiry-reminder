# free-resource-expiry-reminder

A small command-line tool that tracks expiry dates of free domains, servers and plans, and reminds you before they lapse.

## What it should do

- Read a JSON file listing resources: name, type (domain / server / plan / other), expiry date (YYYY-MM-DD), and how many days before expiry to start reminding.
- For each resource, compute days remaining from today.
- Print a clear report grouped by status: expired, expiring soon (within its remind window), and OK.
- Support a `--today YYYY-MM-DD` option so results are testable.
- Exit code 0 when nothing needs attention, 1 when something is expired or expiring soon.

## Sample data

See `sample.json`. All entries are fictional examples.

## Status

Spec only. Implementation welcome via pull request. Python 3 standard library only, with tests.
