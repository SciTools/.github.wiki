[Lint (software) - Wikipedia](https://en.wikipedia.org/wiki/Lint_%28software%29)

The following applies to all SciTools repositories except Cartopy, which has its own independent team of awesome developers.

# Which linters

We mainly use the [Scientific Python Library Development Guide](https://learn.scientific-python.org/development/) to dictate which linting tools check our repositories. Our 'compliance' is maintained by using the automated [sp-repo-review](https://github.com/scientific-python/repo-review) tool, as a [pre-commit hook](https://pre-commit.com/).

We sometimes alse choose linting tools that are not covered by Scientific Python. To ensure a consistent developer experience across repositories, we record our standard list of linting tools in a [template `.pre-commit-config.yaml`](https://github.com/SciTools/.github/blob/main/templates/.pre-commit-config.yaml), which all repos are expected to align with as closely as possible.

# Which rules

The following linting tools categorise their rules, which allows use to easily choose which types of rules we want to opt-in or opt-out:

- [Repo-review (Scientific Python plugin)](https://github.com/scientific-python/cookie#list-of-checks)
- [Ruff](https://docs.astral.sh/ruff/rules/)
- [MyPy](https://mypy.readthedocs.io/en/stable/error_code_list.html)
- [Numpydoc](https://numpydoc.readthedocs.io/en/latest/validation.html#validation-checks)

We try to apply as many of the rules as possible - both the default one and optional extra ones - then **opt-out** of any specific rules that cannot be applied. Opting-out may be globally agreed for all repositories, or may be repository specific.

All of this - selecting all rules AND opting-out of specific ones - is achieved via each repository's `pyproject.toml` file, which includes sections to configure each of the above tools.

## How to apply all rules

### Repo-review (SP)

All rules are run by default.

### Ruff

```
[tool.ruff.lint]
select = [
    "ALL",
]
```

### MyPy

```
[tool.mypy]
strict = true
enable_error_code = ["ignore-without-code", "redundant-expr", "truthy-bool"]
warn_unreachable = true
```

### Numpydoc

```
[tool.numpydoc_validation]
checks = [
    "all",  # run all tests.
     # Any rule following "all" will be excluded from checks
]
```

## Rules that we opt-out for all repositories

_Please summarise any useful team discussions when listing each of these rules._

### Repo-review (SP)

WIP 🚧

### Ruff

WIP 🚧

### MyPy

WIP 🚧

### Numpydoc

WIP 🚧

## Rules that we opt-out in specific repositories

_Please summarise any useful team discussions when listing each of these rules._

### Repo-review (SP)

WIP 🚧

### Ruff

WIP 🚧

### MyPy

WIP 🚧

### Numpydoc

WIP 🚧

***
