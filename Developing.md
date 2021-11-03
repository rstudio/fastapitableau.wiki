See [CONTRIBUTING.md](https://github.com/rstudio/fastapitableau/blob/main/CONTRIBUTING.md) for instructions on setting up your dev environment.

## Releasing FastAPI Tableau

To publish FastAPI Tableau releases to PyPI, you need access to that project.

See the official guide on [Packaging Python Projects](https://packaging.python.org/tutorials/packaging-projects/) — it's the source for all of this.

### Step 1: Get everything ready.

1. Check that everything’s good to go. This probably includes the following.
   - All the changes for this release are merged into `main`.
   - CI is passing.
   - Know your version number and its corresponding tag (e.g. 1.1.0, `v1.1.0`).
   - Do you have accounts on TestPyPI and PyPI? Can those accounts access FastAPI Tableau? (I don’t know if you can even share projects across accounts like that…)
2. Create a branch for release prep. The name doesn’t matter. I just created `toph/1.1.1-release-prep`.
3. Update the [changelog](https://github.com/rstudio/fastapitableau/blob/main/CHANGELOG.md), which follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)'s specification.
   - Move the stuff from under `## [Unreleased]` to a new heading for your version, e.g. `## [1.1.0] - 2021-11-03`. Keep the Unreleased heading.
   - Update the links at the bottom of the document. Your new versions’s heading gets a link comparing its tag (which you haven’t made yet — it’s fine) to the prior release. Change `[unreleased]`’s URL to compare the new tag to `HEAD`.
4. Update [setup.cfg](https://github.com/rstudio/fastapitableau/blob/main/setup.cfg) with the new version number. Make sure it includes any new dependencies. (You'll find out if it doesn't in a few minutes).

### Step 2: Upload a build of the package to TestPyPI and install it in a new virtual environment.

The official Python docs suggests making sure `twine` and `build` are up to date, which you can do with `pipenv update`. (Aside: While writing this up, I discovered that Pipenv cannot update a single package at once, and this issue has been open for years. So many signs are pointing to switching to Poetry…)

1. Build the package, which you can do with `just build`. You should see two files appear under for this version, a `.whl` and a `.tar.gz`. (cf. [Packaging Python Projects > Generating distribution archives](https://packaging.python.org/tutorials/packaging-projects/#generating-distribution-archives))
2. Upload the distribution archives to TestPyPI. (cf. [Packaging Python Projects > Uploading the distribution archives](https://packaging.python.org/tutorials/packaging-projects/#uploading-the-distribution-archives) and [Using TestPyPI](https://packaging.python.org/guides/using-testpypi/)). You'll need
   - Run `python3 -m twine upload --repository testpypi dist/*`. At the prompts, enter `__token__` as your username and your TestPyPI API token as the password.
   - Alternatively, put `TESTPYPI_TOKEN=<your_token>` in `.env` and run `just testpypi-upload`.
1. Create a new virtual environment and install your package from TestPyPI. (cf. [Packaging Python Projects > Installing your newly uploaded package](https://packaging.python.org/tutorials/packaging-projects/#installing-your-newly-uploaded-package))
   - From within your virtualenv, run `python3 -m pip install --index-url` [`https://test.pypi.org/simple/`](https://test.pypi.org/simple/)` --extra-index-url` [`https://pypi.org/simple/`](https://pypi.org/simple/)` fastapitableau`. This will allow you to install the new version from TestPyPI and its dependencies from actual PyPI.
   - Make sure the right version number shows in the resulting logs.
   - Make sure you can run `from fastapitableau import FastAPITableau` in Python.
   - Install Uvicorn into your virtualenv and serve some example content.

If there are any issues, return to Step 1.

### Step 3: Push your branch up to `main` and tag the resulting commit.

Merge your release prep branch’s changes back into `main`. The best way to do this is via a PR: you can get a sanity-check review, and make sure everything passes CI.

Run the following, replacing `X.Y.Z` with your new version number, to pull the changes back down on `main` and write a new tag.

```other
git checkout main
git pull
# X.Y.Z is the new release version
git tag -a vX.Y.Z
# for the commit message header use 'Release vX.Y.Z'
# for the commit body, use the changelog contents for the release
git push --tags
```

### Step 4: Upload the package to PyPI for real.

You have two options:

- Run `python3 -m twine upload dist/*`. At the prompts, enter `__token__` as your username and your PyPI API token as the password.
- Put `PYPI_TOKEN=<your_token>` in `.env` and run `just pypi-upload`. Enter `y` at the prompt.

