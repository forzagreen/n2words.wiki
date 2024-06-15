## From fork

### Make sure you have the latest upstream

1. `git fetch upstream`
1. `git merge upstream/master`

### Bump version

1. Update the version number in the _package.json_
1. `npm update`
1. `git add package.json`
1. `git add package-lock.json`
1. `git commit -m "Bump to v1.21.0"`
1. `git push -u upstream master`

### Update fork

1. `git fetch upstream`
1. `git merge upstream/master`
1. `git push`

### Create git tag

1. `git tag v1.21.0`
1. `git push upstream tag v1.21.0`

### Draft release

1. Create _7z_ archive with contents of `/dist`
1. Draft a new release on GitHub
1. Select tag `v1.21.0`
1. _Generate release notes_
1. Add `dist.7z` to release assets
1. Publish
