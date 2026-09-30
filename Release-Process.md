The LDMS Monitoring Stack is built, tested and deployed daily to test changes to the _main_ and the latest release (currently b4.5) branch.

# Main Branch
The _main_ branch is also referred to as the "Top of Tree." This branch is the target of new features and bug fixes. The tip of this branch has only received the github PR tests. Other more substantive functional, scalability and performance testing is performed by individual teams.

Periodically, a large scale functional, scalability and performance test is performed and when the _LDMS User Group_ deems appropriate a release tag is created. This tag triggers the creation of a "Release." A Release consists of:

* A documentation page and link in the Release section of the ovis-hpc/ldms web page
* A _source_ tarball in zip format (.zip)
* A _source_ tarball in compressed tar format (.tar.gz), and
* A _binary_ tarball built from the latest docker build container (currently ovishpc/ldms-dev-ubuntu-2204:latest-amd64)

## Pull Requests

Contributors cannot make changes to the _main_ branch themselves. They must make the change in their local branch of _main_, push these changes to their local branch in _my-user_/ldms and then create a pull request. Typically the contributor will add reviewers who they believe should review the changes. The creation of the pull request triggers the running of a set of github workflows that checks the submission for:
* build correctness
* compatibility with Release 4.3.3
* source formatting errors such as trailing spaces
* etc

The complete list of these workflow based tests can be seen in the .github/workflows directory

After all these tests pass and the reviewers deem the change correct, the request is accepted and the code becomes part of the main branch.

## General Guidelines

### Main Branch
In general, the _main_ branch is the "Wild West." Any changes will be considered whether they be new features, bug fixes, performance improvements, log message updates, or code refactoring. When LDMS User Group community decides that it is time to create a new release, this fact is announced in the user group meeting and a release branch is created. This branch is named for 'bMAJOR.MINOR' where MAJOR is the release major number (currently 4), and the release minor number (currently projected to be 6). The next number in the release name `vMAJOR.MINOR.FIX` is for the release tag as described above and is based on the release branch.

The _main_ branch is not considered the appropriate vehicle for production deployment.

### Release Branches

A _release branch_ includes the features from _main_ at the time it was created, and bug fixes discovered during testing. Release branches are typically supported collectively by the community based on problems found during release testing and production deployment. The duration of this support is determined by the LDMS User Group and the needs of the community at-large. If users are willing to make changes to, support and test older release branches, they may do so.

In some cases new features will be considered in a _release branch_, however, it should be noted that this doubles the maintenance cost as the feature must be supported in the _release branch_ as well as the _main_ branch.


