# .github

The organisation profile repository for [Simul8-dev](https://github.com/Simul8-dev).

GitHub renders `profile/README.md` on the organisation's landing page. That file
is the first thing anyone arriving from a repository sees, so it carries the
positioning statement, the external-party rule, the simulator families grouped
by the outside party each one stands in for, and the invariants that make a
simulator trustworthy.

## What is here

| Path | Purpose |
|---|---|
| `profile/README.md` | The organisation page |
| `.github/workflows/ci.yml` | The shared group CI lane |
| `.github/dependabot.yml` | Weekly action-version updates |

This repository carries no buildable code. The CI lane validates the profile and
the workflow files rather than compiling anything; `make -n help` is one of the
checks it runs, which is why a `Makefile` exists here at all.

## Local checks

```bash
make check    # profile present, workflow and licence files present
make links    # every relative link in the profile resolves
```

## Licence

Apache-2.0. See `LICENSE` and `NOTICE`.
