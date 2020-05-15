 **Trunk Based Development (Branching)**
 A source-control branching model, where developers collaborate on code in a single branch called ‘trunk’, resist any pressure to create other long-lived development branches by employing documented techniques. They, therefore, avoid merge hell, do not break the build, and live happily ever after. In some cases, they create short-lived feature branches, but it is not welcome.

 Let’s have a look at the trunk-based development workflow.

![Diagram](https://github.com/vitech-team/SDLC/wiki/Diagram/Trunk_Based_Development.svg)


Typically we use  **Scaled Trunk-Based Development**

**Best Practices**
* Only fast forward merges to the trunk.
* Disallow pushing to the trunk.
* _Merge squash your multiple changes in your short life branches._
* _Rebasing master against your short-lived branch to keep it up to date is best, do NOT merge master back to your short-lived branch and then back again to trunk, effectively creating multiple merge comments and confusing history._
*  Feature branches must be short-lived.
*  If you are working from a ticketing system, make sure to first mention the ticket number in your commit, and dynamically link them if possible in your repo tool.
* Keep your commit messages as concise as possible, insofar as they make sense.
* _You shouldn't do hotfix in this day and age if you can avoid it, it's best to fix forward and not go back, if there has been another feature released since then that you don't want to be included, then disable it with feature flags. Remember, you want to keep the flow of updates and releases as short and constant as possible, the hotfix will only complicate your life and your repo._
*  Try and understand git commands and internals first before using graphic tools like git "Kraken". There is nothing wrong with them, they can be very helpful, especially when looking at history graphs. However, they are not a replacement for your understanding of how git works.
* Don't ever commit secrets of any king to the repository  -**EVER**.

More info you can get [here](https://trunkbaseddevelopment.com/) and [here](https://medium.com/factualopinions/git-to-know-this-before-you-do-trunk-based-development-tbd-476bc8a7c22f)
