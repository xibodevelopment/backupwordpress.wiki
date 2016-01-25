Before you release you should ensure you've properly tested the plugin.

- Unit Tests Run.
- You've verified the functionality of the plugin locally.
- You've verified the functionality of the plugin on any hosted sites you have access to.

### Release

- Before a release run `npm update` and `composer update`, so that all packages are up to date.
- If there are composer updates you'll need to commit the updated `composer.lock` file back to GitHub.
- Run `grunt build`.

    _To see which tasks this runs, look in `grunt/aliases.yml`, basically, it makes sure CSS is prefixed and minified, as well as the JS, then it ups the version number in all files which reference the plugin version number. then it refreshes the translatable strings._

    _The bumpup task can take an argument: patch|minor|major - by default, it’s patch so it will update the last   digit. To release a minor of major, you’ll need to run the individual tasks that are part of the build task manually and call `grunt bumpup:minor` where you would run `grunt bumpup` - there’s obviously an opportunity for improvement here._

- After checking that version numbers were bumped up correctly, it’s time to prepare the changelog. 

    _You can use the git log as a starting point, run something like `git log X.X.X..HEAD --no-merges --oneline > changelog.txt` where X.X.X is the last release tag_

    _However, you should always handcraft the changelog, a list of git commit messages is not enough.

- You can also write an upgrade notice if deemed useful
- The changelog should be added to `readme/readme-footer.txt`
- Now run `grunt release`

    _This will copy the necesary plugin files to `releases/svn/trunk`, you’ll then need to manually create a tag  folder in `svn/tags` for the new version (another opportunity for automating)._
    _It will also create a zip file that you can use to quickly test it works on a test site_

- Then either using the svn CLI or Cornerstone, you need to svn commit the tag folder and the trunk folder, after adding all the new files/changes