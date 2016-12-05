### General Notes

**To Install Node & NPM on Windows**  

1. Install [NVM-Windows](https://github.com/coreybutler/nvm-windows)
2. Add NVM_HOME (..\AppData\Roaming\nvm) and NVM_SYMLINK (C:\Program Files\nodejs) to System Variables.
The symlink variable allows you to run different versions of node without having to set your path var to ..\nvm\v6.7.0 (for example).
3. Then install the windows updater for NPM (`npm install -g npm-windows-upgrade`)
4. Then run the tool (`npm-windows-upgrade`). Select your version (NOTE: need to run shell as admin)

**To Update Node**  

1. `nvm list` to see installed and used node versions
2. `nvm list available` (check highest version in 'CURRENT')
3. `nvm install latest` to install latest
4. `nvm use 6.7.0` (to use 6.7.0 for example)
5. Reinstall npm-windows-upgrade (it gets removed once you update node)

**To Update NPM**  

1. `npm -v` to see installed version
2. `npm show npm@* version` scroll down to find latest version
3. `npm-windows-upgrade` Select your version

**Git Push From Init**  

1. Initialize empty git repo
2. Setup repo on GitHub
3. `git remote add origin <url_git_repo>`
4. `git pull origin master -s recursive -X ours --allow-unrelated-histories`
5. `git push --set-upstream origin master`

**Git Merge Branch**  

1. `git checkout master`
2. `git pull origin master`
3. `git merge test`
4. `git push origin master`

### Helpful 'Getting Started' Guides

[React, Webpack, and TypeScript](https://www.typescriptlang.org/docs/handbook/react-&-webpack.html)

### Other Resources

[Learning Rollup](https://code.lengstorf.com/learn-rollup-js/)
