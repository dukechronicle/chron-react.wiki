Most errors with building can be fixed with all or some subset of the following:
- `npm install` and restarting the packager
- (**warning**: will delete any file/directories that are untracked by git, including anything in `.gitignore`) `git clean -dfx` and then `npm install`
  - `git clean -dfx` will do exactly what the warning above says. Sometimes `npm install on its own is insufficient to get the depenencies right, or sometimes there are residual generated files that are in `.gitignore` that need to be cleaned up.
- Installing [watchman](https://facebook.github.io/watchman/)
- If watchman was already installed, then [`watchman watch-del-all`](https://facebook.github.io/watchman/docs/cmd/watch-del-all.html)
- (**warning**: type this in correctly, and make sure it's not deleting anything else important) `rm -rf $TMPDIR/react-native-packager-*`