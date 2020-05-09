_Note: this page overlaps with the [Technical Roadmap](https://github.com/glizzan/glizzan-concord/wiki/Technical-Roadmap)._

"Kybern" is the governance-focused user-facing website which is meant primarily to expose the core functionality of Concord as well as provide helpful functionality for users that specifically want governance help.

Here's the plan for getting the site up and running:

- ~~create a new repository with concord as a dependency~~
- ~~create basic accounts so people can actually sign up~~
- ~~design better UX base for core governance functions like changing permissions, roles, owners, etc~~
- ~~implement this UX and hook it up to backend~~
- ~~add forum and post resources~~
- ~~add the ability to comment on things~~
- put site on server & make usable (see below)
- refactor stuff (mostly from kybern into concord, I think)
- fix how members join groups (make separate display for it, but also give options beyond someone in the group adding them)

##### put site on server & make usable
- ~~when registering for an account, include an email confirmation step~~
- ~~require a unique code during registration~~
- ~~add change password stuff while we're at it~~
- ~~validate email address to make it unique~~
- ~~restrict most views to logged in users~~
- put site on Heroku (will need to switch from sqlite to postgres at this step, which means I'll have to stop destroying my databases, sadly; will probably also need to sign up for third party email service)
- get those Kybern tests running so they can be part of deployment process
- create and document steps for deployment to Heroku
