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

In general, the _main_ branch is the "Wild West." Any changes will be considered whether they be new features or bug fixes. When LDMS User Group community decides that it is time to create a new release, this fact is announced in the user group meeting and 
