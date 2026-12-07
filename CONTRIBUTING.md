# Contributing to Rhylthyme

Thanks for taking a look. Rhylthyme schedules work a person carries out
against a clock: recipes, lab protocols, run-of-shows and workouts, written
as parallel tracks of timed steps with shared equipment. Contributions of
every size are welcome, from a typo fix to a new importer.

## Where does my change go?

| You want to… | Repository |
|---|---|
| Change the Python library or the `rhylthyme` command | [rhylthyme](https://github.com/rhylthyme/rhylthyme) |
| Change the program format (JSON Schema) | [rhylthyme-spec](https://github.com/rhylthyme/rhylthyme-spec) |
| Add or fix an example program | [rhylthyme-examples](https://github.com/rhylthyme/rhylthyme-examples) |
| Import a new recipe, protocol or workout source | [rhylthyme-importers](https://github.com/rhylthyme/rhylthyme-importers) |
| Change the timing engine, SVG chart or `<rhylthyme-timeline>` element | [rhylthyme-timeline](https://github.com/rhylthyme/rhylthyme-timeline) |
| Change the MCP server at mcp.rhylthyme.com | [rhylthyme-mcp](https://github.com/rhylthyme/rhylthyme-mcp) |
| Plot programs from R | [rhylthyme-r](https://github.com/rhylthyme/rhylthyme-r) |
| Improve docs.rhylthyme.com | [rhylthyme-docs](https://github.com/rhylthyme/rhylthyme-docs) |

The web app at rhylthyme.com and the iOS, Android and macOS apps are not
open source. Report problems with them as an issue on
[rhylthyme](https://github.com/rhylthyme/rhylthyme/issues) or by email to
support@rhylthyme.com.

## Your first contribution

- Issues labelled
  [`good first issue`](https://github.com/search?q=org%3Arhylthyme+label%3A%22good+first+issue%22+state%3Aopen&type=issues)
  are small, self-contained and say how to check you are done.
- Comment on the issue before you start, so two people don't do the same work.
- Not sure where to begin, or whether an idea fits? Ask in
  [Discussions](https://github.com/rhylthyme/rhylthyme/discussions).

## Setting up

The quickest way is a Codespace: the **Open in GitHub Codespaces** button in
the [rhylthyme README](https://github.com/rhylthyme/rhylthyme#readme) gives
you the library, the spec and the examples, installed and ready for
`make test`.

On your own machine you need Python 3.12 or newer. The tests expect
`rhylthyme-spec` and `rhylthyme-examples` beside the `rhylthyme` checkout, the
way CI lays them out; the Codespace's setup script does that for you here too:

```bash
mkdir rhylthyme-dev && cd rhylthyme-dev
git clone https://github.com/rhylthyme/rhylthyme.git
python3.12 -m venv .venv && source .venv/bin/activate
bash rhylthyme/.devcontainer/post-create.sh   # clones the two siblings, installs everything editable
cd rhylthyme && make test-fast
```

The [contributing guide](https://docs.rhylthyme.com/development/contributing/)
on the docs site has more, including how the prompt evaluation is
re-baselined.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Make the change, with a test when it changes behaviour.
3. Run the checks. In `rhylthyme` that is `make ci-test` (formatting with
   Black and isort, flake8, the tests); other repositories list theirs in
   their README.
4. Any program JSON you add or change must validate:
   `rhylthyme validate path/to/program.json --strict`.
5. Open the pull request and fill in the template. Small, focused PRs are
   reviewed fastest.

Two rules that apply everywhere: code must work for any program, so never
hard-code step ids or names from a particular example; and durations are
seconds or time strings such as `"5m"` or `"1h30m"`.

## Reporting bugs and security issues

Use the issue forms for bugs and ideas. Please report security problems
privately, as described in [SECURITY.md](SECURITY.md), not in a public issue.

## Conduct

Everyone taking part is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

By contributing you agree that your contribution is licensed under the
Apache License 2.0, the licence of every public Rhylthyme repository.
