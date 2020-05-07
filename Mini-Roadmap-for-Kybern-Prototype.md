_Note: this page overlaps with the [Technical Roadmap](https://github.com/glizzan/glizzan-concord/wiki/Technical-Roadmap)._

"Kybern" is the governance-focused user-facing website which is meant primarily to expose the core functionality of Concord as well as provide helpful functionality for users that specifically want governance help.

Here's the plan for getting the site up and running:

- ~~create a new repository with concord as a dependency~~
- ~~create basic accounts so people can actually sign up~~
- ~~design better UX base for core governance functions like changing permissions, roles, owners, etc~~
- ~~implement this UX and hook it up to backend~~
- ~~add forum and post resources~~
- ~~add the ability to comment on things~~
- add email & confirmation to accounts plus maybe sign up code? (no notifications yet)
- put the site on Heroku (switch to postgres since sqlite won't work on Heroku; set up tests to run on Github hooks and/or before pushing to production; make sure email works)
- refactor stuff (mostly from kybern into concord, I think)

Some of the additions/implementations will be in Kybern, some will be in Concord.  As I go, I will try to take notes on the basics of building a prototype that uses Concord as a backend.