# Contributing

Thank you for helping. [Develop](README.md#develop) in the README lists the folders and what GitHub
checks. [docs/architecture.md](docs/architecture.md) is the source of truth for the design.

## Run the checks

You need the Go version in `go.mod` and `make`. The Makefile downloads its Go tools into `bin/`.

| Command | What it does | Also needs |
| --- | --- | --- |
| `make test` | Unit tests, and controller tests against a local API server | |
| `make lint` | The linter. `make lint-fix` repairs what it can | |
| `make test-e2e` | Builds both images, creates a Kind cluster and runs the acceptance test | Docker, kind, kubectl, helm |
| `node --test test/ui/console.test.mjs` | Tests of the console scripts | Node |

`make test-e2e` uses its own cluster, `box-operator-test-e2e`, and does not touch your kubectl
context. It deletes the cluster when the test passes. After a failure the cluster stays, so that you
can look at it, and `make cleanup-test-e2e` deletes it. If Box does not start on your machine, see
[Requirements](README.md#requirements).

## Generated files

Do not edit these by hand. Change the source, run the command and commit the result.

| After a change to | Run |
| --- | --- |
| The types or `+kubebuilder` markers in Go | `make manifests generate helm-chart` |
| Files under `config/` or `hack/chart` | `make helm-chart` |

`make helm-chart` regenerates `dist/chart` and `dist/install.yaml`. It needs `perl` and
[kubebuilder](https://book.kubebuilder.io/). Use the kubebuilder version that
[checks.yml](.github/workflows/checks.yml) names, because another version can write different files.

## Pull requests

- Keep each pull request to one change, and link its issue.
- Say what changes and why, and how you tested it.
- Add or update a test when behavior changes, and update the docs that describe it.
- Run `make test` and `make lint` first. Run `make test-e2e` too when you change how a Box starts or
  how a policy reaches it. GitHub runs all three on each pull request.
- Commit the generated files. The "Checks" workflow generates them again and fails on a difference.
