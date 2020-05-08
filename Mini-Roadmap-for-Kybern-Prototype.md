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

##### put site on server & make usable
- when registering for an account, include an email confirmation step
- require a unique code during registration (so I can limit sign ups for now) (I think I'll need to override whatever django-registration's doing with the form, so I need to figure out what's handling that form and get it and, using super, add the 'check code' step.  oh also add code field to template obviously.)
- add change password stuff while we're at it
- decide whether to restrict views by default to logged in users
- put site on Heroku (will need to switch from sqlite to postgres at this step, which means I'll have to stop destroying my databases, sadly; will probably also need to sign up for third party email service)
- get those Kybern tests running so they can be part of deployment process
- create and document steps for deployment to Heroku
