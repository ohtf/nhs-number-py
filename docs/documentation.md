---
authors: Dr Marcus Baw, Dr Anchit Chandran
---

The main documentation site is at <https://ohtf.github.io/nhs-number-py/>. Pushes of code to the `main` branch will automatically trigger a publication to GitHub Pages.

Non-`main` branches of the documentation are no longer automatically published for review purposes:

## Zensical

We use [Zensical](https://zensical.com/) for the documentation site.

You can suggest changes directly through PRs.

When developing the documentation site, we recommend the use of a linter such as [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint) for VSCode to standardise formatting.

To serve the docs locally with live reload, install `requirements.txt` in a virtual environment using Python 3.11 or later, then run:

```bash
s/docs
```

The shortcut opens the preview in your browser on the first free port from 8000 to 8030. Run `s/docs --no-open` to skip opening the browser, or `s/docs -a localhost:8080` to choose the port yourself.

## GitHub Pages dependencies

The Pages build and the required PR checks install Zensical and its dependencies from `requirements-docs.txt`, with exact versions and hashes. If a Dependabot update leaves incompatible pins, regenerate the lock before merging. To refresh it for the Linux Python 3.13 runner, run this from the repository root with [uv](https://docs.astral.sh/uv/):

```bash
printf '%s\n' zensical |
  uv pip compile --python-version 3.13 --python-platform x86_64-unknown-linux-gnu \
    --generate-hashes --only-binary :all: --constraint requirements.txt \
    --upgrade --output-file requirements-docs.txt -
```

Review the changes to the lock and build the site in a clean Python 3.13 environment:

```bash
python -m pip install --require-hashes --only-binary :all: -r requirements-docs.txt
zensical build --clean
```
