How to prepare pull request for merging to main branch by doing "squash" or "rebase" on it:

https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request


## How to bump version

Install `bumpversion` (`pip install bumpversion`) and then bump version with one of:

- `bumpversion patch`: `0.1.0` -> `0.1.1.dev0`
- `bumpversion release`: `0.1.1.dev0` -> `0.1.1`
- `bumpversion minor`: `0.1.1` -> `0.2.0.dev0`
- `bumpversion major`: `0.1.1` -> `1.0.0.dev0`
- `bumpversion dev`: `0.2.0.dev0` -> `0.2.0.dev1`
- `bumpversion release`: `0.2.0.dev1` -> `0.2.0`

This will update all relevant and needed `version` strings in the source code. No need to update versions manually!

## TODO

* Debugging (PTVS and PyCharm)
* Code style and configuring IDE
* git workflow
* Testing
* Travis CI and Appveyor
* PYPI Releases
* Chocolatey and nuget
* Design and implementation notes
* Third-party dependencies



