# Contributing

First-time contributors are welcome. Open the repository's **Issues** tab and look for the **good first issue** label. Each starter issue suggests a place to begin and describes how to check the result. If someone is already working on your issue, coordinate in its comments or choose another one.

1. Use GitHub's **Fork** button and clone your fork locally.
2. Create a branch from `main`, for example `git switch -c improve-csv-docs`.
3. Make one focused change. Update the README if command behavior changes and cover new behavior with a test in `test_cli.py`. Use temporary files in tests and stick to the standard library.
4. Run `python -m unittest -v` with Python 3.11 or newer.
5. Commit and push your branch to your fork. Open a pull request targeting the upstream repository's `main` branch. Include a short description, the checks you ran, and `Fixes #123` with the actual issue number if applicable.

You can open a draft pull request for early feedback. For a bug report, include your Python version, the command you ran, and a small example that reproduces the problem. Use sample data instead of credentials or private files.
