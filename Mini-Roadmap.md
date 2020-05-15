_Note: this page overlaps with the [Technical Roadmap](https://github.com/glizzan/glizzan-concord/wiki/Technical-Roadmap)._

## Mini Roadmap 2: Basic Improvements

- fix how members join groups https://github.com/glizzan/kybern/issues/9
- fix comment permissions https://github.com/glizzan/kybern/issues/5
- expose foundational permission and governing permission to user https://github.com/glizzan/kybern/issues/8
- think through metapermissions from a user perspective
- refactor stuff (mostly from kybern into concord, I think)

**Lower priority**
- switch from CDNs to locally hosted staticfiles (will hopefully be able to use [whitenoise](https://devcenter.heroku.com/articles/django-assets) rather than s3 on heroku)
- document how to deploy to Heroku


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

