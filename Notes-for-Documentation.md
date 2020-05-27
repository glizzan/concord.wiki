This page contains information that should be incorporated into the documentation eventually.

### What happens to open invitations when a group switches from "invite only" to "no member can join", for example?

More generally, what happens if the permission or condition_template is changed *after* an action passes a permission, hits a condition template, and generates a condition?

Because the action goes through the *absolute current* permissions pipeline each time it's tested, actual condition items generated, such as invitations to approve/reject, will become invalid.  Once they're successfully resolved (or even in some cases just updated), they trigger the action to try again, but upon trying again the action no longer successfully passes through the permissions pipeline (or if it does, it does so for different reasons) and/or it no longer has a condition item which matches the condition_template set on the action, so a new one is generated.

For our invitation example, this means that when the invited user approves, resolving the ApproveCondition, the AddMember action is triggered to try again.  But the actor associated with the AddMember position likely no longer has the action, unless they were, for example, a Governor.