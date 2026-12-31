# checks

Runnable guards extracted from the patterns in `../patterns/`.

Each check should be able to fail a run on its own. A function that returns a warning nobody reads
is not a check.

Conventions:

- A check takes the thing it is guarding and either returns cleanly or raises. No silent booleans
  that a caller can forget to test.
- A check ships with the case that motivated it, as a test. The failure that created the check is
  the first thing it should be proven against.
- A check that depends on a field being populated must assert that the field is populated, on the
  whole set, before it trusts the comparison. Most of the patterns in this repo are variations on
  skipping that step.
