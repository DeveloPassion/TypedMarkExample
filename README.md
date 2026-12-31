# TypedMark Example

A minimal publishable TypedMark `0.5.0` system used to exercise the reference
tooling in [DeveloPassion/TypedMark](https://github.com/DeveloPassion/TypedMark).

The system defines one `note` type, one scaffolded welcome note, and one saved
view, `notes`, a table of every note by title. Instantiating it must produce a
self-contained working collection that:

- retains the system's schemas, templates, and saved view;
- records `@developassion/typedmark-example` version `0.5.0` as composition
  provenance;
- uses a caller-supplied collection identity;
- omits the source system's `version` and `scaffold`; and
- validates without access to this source directory.

The system intentionally has no `.typedmark/history.md`. An attempted automatic
upgrade from an earlier version therefore requires manual classification instead
of guessing migration operations.

Version `0.5.0` is version `0.1.0` with the files at edition `0.5.0` of the
specification. No type, field, or view changes. In a collection made from `0.1.0`,
the `update` command stops, because there is no history. Raise the files of the
collection with the `upgrade` command:

```sh
bun TypedMark/src/cli.ts upgrade my-notes --schemas TypedMarkSpecification/schema/json-schema --write
```

The collection then works as a new one does, but still names version `0.1.0` as
its source.

See the exercise records of [0.5.0](evidence/0.5.0.md) and
[0.1.0](evidence/0.1.0.md) for the exact revisions and observed validation outcomes.
