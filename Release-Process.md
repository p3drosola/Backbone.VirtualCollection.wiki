Contribution management process for project admins looks something like this:

- discuss/edit/merge PR's
- gulp test
- gulp build-all
- npm version patch
- git push && git push --tags
- npm publish
- [update changelog](https://github.com/p3drosola/Backbone.VirtualCollection/wiki/Changelog/_edit)