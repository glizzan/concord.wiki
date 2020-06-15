_Note: this page overlaps with the [Technical Roadmap](https://github.com/glizzan/glizzan-concord/wiki/Technical-Roadmap)._

## Mini Roadmap 2: Basic Improvements

User experience:

- change how members join groups [#9](https://github.com/glizzan/kybern/issues/9)
- ~~expose foundational permission and governing permission to user [#8](https://github.com/glizzan/kybern/issues/8)~~
- ~~expose "edit group" and "delete group" functionality~~
- create a "leave this group" functionality
- misc permissions stuff:
  - set up infrastructure to check user permissions and only show actions the user can do
  - enforce view permissions consistently
  - think through metapermissions from a user perspective
  - plus the stuff listed here [#19](https://github.com/glizzan/glizzan-concord/issues/19)
- improve roles [#21](https://github.com/glizzan/glizzan-concord/issues/21)
- most (all?) of [these appearance improvements](https://github.com/glizzan/glizzan-concord/issues/24)
- minor:
  - fix comment permissions [#5](https://github.com/glizzan/kybern/issues/5)
  - ~~fix error when group name has an apostrophe [Kybern #6](https://github.com/glizzan/kybern/issues/6)~~

Developer experience:

- refactor stuff, largely from Kybern into Concord (see [#33](https://github.com/glizzan/glizzan-concord/issues/33))
- improve documentation & hygiene (see [#30](https://github.com/glizzan/glizzan-concord/issues/30), [#31](https://github.com/glizzan/glizzan-concord/issues/31) plus general improvement of documentation)
- refresh type hints and include type checking in tests 
- set up [logging](https://github.com/glizzan/glizzan-concord/issues/28)
- [update how validation works](https://github.com/glizzan/glizzan-concord/issues/52)
- once the action that provokes a condition is resolved, you shouldn’t be able to update the condition
- figure out how to archive actions, both for performance reasons and because delete actions lose their targets.
- Determine criteria for including resources in Concord vs in extensions.  Right now only comments are there, but theoretically people shouldn't have to-re-implement forums & posts either.  Other options for core Concord resources are lists/tables/policies.
- minor:
  - fix linting in Kybern so tests pass
  - document how to deploy to Heroku
  - switch from CDNs to locally hosted staticfiles (will hopefully be able to use [whitenoise](https://devcenter.heroku.com/articles/django-assets) rather than s3 on heroku)
  - remove forms from concord (might want to delete it entirely, leaving a link to it in version control, or put it in another branch, or something?)
  - do sweep of the Concord repo and handle all remaining BUG:, FIXME:, HACK:, or move them to the issue tracker (once this is done, no more use of BUG:, FIXME:, HACK:, etc.)
  - calls in vue to backend should use url template tag, not hard coded urls


# Past Mini Roadmaps

## 1: Get the site up and running 

"Kybern" is the governance-focused user-facing website which is meant primarily to expose the core functionality of Concord as well as provide helpful functionality for users that specifically want governance help.

Here's the plan for getting the site up and running:

- ~~create a new repository with concord as a dependency~~
- ~~create basic accounts so people can actually sign up~~
- ~~design better UX base for core governance functions like changing permissions, roles, owners, etc~~
- ~~implement this UX and hook it up to backend~~
- ~~add forum and post resources~~
- ~~add the ability to comment on things~~
- ~~put site on server & make usable (see below)~~
- ~~better user-facing errors for failed/waiting actions~~
- ~~fix approval issues [Done](https://github.com/glizzan/kybern/pull/10)~~

##### put site on server & make usable
- ~~when registering for an account, include an email confirmation step~~
- ~~require a unique code during registration~~
- ~~add change password stuff while we're at it~~
- ~~validate email address to make it unique~~
- ~~restrict most views to logged in users~~
- ~~switch kybern backend to postgres, switch to keeping migrations~~
- ~~get those Kybern tests running so they can be part of deployment process~~
- ~~create separate settings for local & production~~
- ~~deploy to Heroku (see [guide 1](https://realpython.com/migrating-your-django-project-to-heroku/), [guide 2](https://tutorial-extensions.djangogirls.org/en/heroku/))~~
- ~~set up third party email service~~
- ~~set up domain name so it's kybern.org and not the heroku name~~
- ~~set up https (WOW that's simple on heroku~~
- ~~fix http errors so in production it shows something nice (along with maybe an email to send errors to)~~

