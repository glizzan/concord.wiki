# Three Month Roadmap

### Milestones

* [Improve UX for Concord-specific features (roles, permissions, conditions, etc)](https://github.com/glizzan/glizzan-concord/milestone/1)
* ~~[Create templating system](https://github.com/glizzan/glizzan-concord/milestone/2)~~
* [Create basic accounts](https://github.com/glizzan/glizzan-concord/milestone/3)
* [Create basic comments](https://github.com/glizzan/glizzan-concord/milestone/4)
* [Add basic integrations](https://github.com/glizzan/glizzan-concord/milestone/5)

### Issues (excluding issues assigned to milestones)

* ~~[Extend permissions system to include "read" / "view" permissions](https://github.com/glizzan/glizzan-concord/issues/14)~~
* [Important permissions update](https://github.com/glizzan/glizzan-concord/issues/19)
* [Handle dependencies upon deletion](https://github.com/glizzan/glizzan-concord/issues/15)
* [Add forum and post resources](https://github.com/glizzan/glizzan-concord/issues/12)
* [Add policies resources](https://github.com/glizzan/glizzan-concord/issues/13)

### Other 

* Get forums up and running again, rename to the new governance platform, and map out roadmap for it in that project's repo
* Misc technical debt:
  * refactor out forms (might want to delete it entirely, leaving a link to it in version control, or put it in another branch and then delete it)
  * fix git history to get rid of the 600,000 additions (largely here but maybe elsewhere)
  * change “governor” to “steward” and “owner” to something less property-evoking  

# Six Month Roadmap

* Improve performance
  * set up performance tests at scale, possibly with generated data
  * [Fix conditions_check method on actions model](https://github.com/glizzan/glizzan-concord/issues/16)
* New integrations: third party payment platform(s) - patreon, opencollective, stripe, etc
* New conditionals:
  * supermajority (configurable - 2/3, 3/4, 90%, etc)
  * basic sortition/jury
  * complex/configured approvals (need an approval from someone in role X AND role y)
  * vote for options (instead of yes/no, vote for ABC)
* [Make a registered apps type helper](https://github.com/glizzan/glizzan-concord/issues/17)
* [Misc permission updates](https://github.com/glizzan/glizzan-concord/issues/18)
* Actually validate state_changes
* [Rethink clients](https://github.com/glizzan/glizzan-concord/issues/20)
* add “note” or “explanation” field to all actions (possibly obviated by comments on actions?)
* Misc technical debt:
  * once the action that provokes a condition is resolved, you shouldn’t be able to update the condition
  * need a new way to limit owners of PermissionedModel to communities
  * make BaseStateChange into an explicit abstract base class, so subclasses *have* to implement validate and implement methods

# Twelve Month Roadmap

* Enable "nested" and "federated" communities
* New conditionals - time to tackle some more complex options:
  * liquid democracy
  * ranked choice voting
* Allow users to merge templates into existing structure (rather than having all templates be applied “greenfield”)
* Misc technical debt:
  * I thought I did the work so adding an owner role adds to all roles, adding an owner adds to all members, etc.; should confirm or stop assuming.
  * Do sweep of the Concord repo and handle all remaining BUG:, FIXME:, HACK:, or move to issue tracker (once this is done, no more use of BUG:, FIXME:, HACK:, etc.)
