## Knowledge bundle

`knowledge/` is an OKF v0.3 bundle. Read it with the `okf-consume` skill and write it with `okf-generate`. `.githooks/pre-push` gates it with upstream `validate.py --strict`. Write it back in the same commit as the code.
Gate: `make lint-knowledge`, which `make test` depends on.
