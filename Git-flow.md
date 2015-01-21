# Info

*Git flow - a successful Git branching model*

http://nvie.com/posts/a-successful-git-branching-model/

*Original git-flow implementation*

https://github.com/nvie/gitflow

*Improved git-flow implementation (we used this)*

https://github.com/petervanderdoes/gitflow

*Git-flow cheat sheet*

http://danielkummer.github.io/git-flow-cheatsheet/

# In MegaGlest

MegaGlest 3.11.0 was our first release using both the Git flow approach and the implementation by Peter van der Does. It wasn't perfect (we had the version set before doing the release branch, megaglest-data only had a single branch at the time), but it went well.

Here's how we did it:

> (1) in the megaglest-source repository, on the 'develop' branch, use "git flow release start 3.11.0" to create a release branch.

> (2) in the megaglest-source repository, on the 'release' branch, run "git flow release publish 3.11.0"

> (3) in the megaglest-source repository, on the 'release' branch, run "git flow release finish 3.11.0", then "git push --tags"

> (4) in the megaglest-data repository on the 'master' branch, "git tag 3.11.0" and "git push --tags"

> (5 or on beginning) in the megaglest-data repository, create a new 'develop' branch based on the current 'master' branch there ("git branch develop; git checkout develop" [when you are on master])

> (6) in the megaglest-source repository, on the 'develop' branch, commit the reference to the megaglest-data repository's 'develop' branch

> in the future even if data repository will have "release" branch then better is finish this first and then on source repository point to data "master"

Terminal output running the above commands: 

https://paste.kde.org/punqvxect/6yujgt