## Creating a new release

1. update CHANGELOG.md (don't commit, just leave modified)
2. `npm run bump:patch`
3. `git push --tags origin dev`
4. `npm publish ./`
5. go to the github safe-app releases page and click on tags -> <version you just made> -> Add Release Notes
6. copy/paste the changes/dependency updates from CHANGELOG.md into here