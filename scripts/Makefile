# Keep in sync with .github/actions/setup-python, which CI uses instead.
export UV_PYTHON ?= 3.12

# Separate from .venv: syncing only the lint group there would uninstall the project.
VENV_LINT = venv.lint
VENV_LINT_BIN = $(VENV_LINT)/bin

# This is what we pass to git ls-files.
LS_FILES_INPUT_STR ?= 'src/*.py'

.PHONY: default
default: format lint

# The same as format, but will throw a non-zero exit code
# if the formatter had to make changes.
.PHONY: ci.format
ci.format: format
	git diff --exit-code

.PHONY: install
install:
	uv sync --locked --group test

.PHONY: install.lint
install.lint:
	UV_PROJECT_ENVIRONMENT=$(VENV_LINT) uv sync --locked --only-group lint

.PHONY: format
format: install.lint
	./$(VENV_LINT_BIN)/black \
		--verbose \
		$$(git ls-files $(LS_FILES_INPUT_STR))

.PHONY: lint
lint: install.lint
	./$(VENV_LINT_BIN)/ruff \
		check \
		$$(git ls-files $(LS_FILES_INPUT_STR))
