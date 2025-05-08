# Releasing a new version

In order to release a new version, you can:

1. Change the package.json `version` + create a commit
1. Create a tag at this commit - `git tag v5.x.x`
1. Push the commit and tag to `master` - `git push --follow-tags`
1. Wait until CI has created all the prebuilt binaries
1. Run `npm release`
1. Create the GitHub release

Unfortunately, as of May 2025, the CI workflows for building prebuilt binaries is broken because of runner OS deprecations and bumps. You'll first need to fix this.

# Updating the prebundled SQLite

1. Go to the SQLite [download page](https://sqlite.org/download.html)
1. Download the latest `sqlite-autoconf-XXXXXXX.tar.gz` file
1. Replace the existing one in `deps/`
1. Update the version in `deps/common-sqlite.gypi`
1. Update the README
1. Commit this (ideally with a locally calculated sha3-256sum that matches the one on the download page)

An example commit is [here](https://github.com/TryGhost/node-sqlite3/commit/1609684658a881aeff583daf3d810e499bf7bb74).