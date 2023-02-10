To use Poetry for package and dependency management in your Python projects, first install Poetry on your development workstation. As of February 2023, the installation command to install poetry on Mac, Unix, or Windows (WSL) is:

```
curl -sSL https://install.python-poetry.org | python3 -
```

For additional details, or other platforms, see the [installation instructions on the Poetry site](https://python-poetry.org/docs/#installation).

Poetry will install "system-wide" so you only need to install it once.

Once you've installed Poetry correctly, run:

```bash
poetry --version
```

If this command returns a version number, Poetry is ready to use.

**Pro Tip**: since Poetry is a command line tool, you'll also want to [install the Poetry tab completions for your specific shell](https://python-poetry.org/docs/#enable-tab-completion-for-bash-fish-or-zsh).