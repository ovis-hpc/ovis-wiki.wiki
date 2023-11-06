# Versions

## Modified Semantic Version

OVIS/LDMS roughly follows [Semantic Versioning](https://semver.org) guidelines. The most notable exception is that the meanings of MAJOR, MINOR, and PATCH are somewhat different. Some examples of our release versions:

    4.3.8
    4.3.8-rc.2

Note also that _build metadata_ is currently appended with a _-_ rather than a _+_.

Version strings necessarily differ from the Modified Semantic Versioning format in various contexts, but wherever possible the differences will follow well-defined rules making them easy for humans to match together, and easy to programmatically automate.

## Versions in Git Release Tags

Git release tags must always be _annotated_ tags (and optionally may be signed).

Git release tags are just the Modified Semantic Version with a common prefix:

    OVIS-<Modified Semantic Version>

For instance:

    OVIS-4.3.8

NOTE: In the future we should convert from using the prefix "OVIS-" to using the prefix "v" to be more consistent with common practice.

## Versions in the Build System (i.e. autoconf/make)


## Versions in RPM packages

RPM packages are one area where the version string must be changed from the the Modified Semantic Version.

RPM packages have two version-like fields, one named "Version", and the other named "Release". For the most part (at least as of RHEL8), the OVIS/LDMS version should only appear in _Version_ field. The _Release_ field should be left to eh use of the end packager, denoting only changes to the spec file (and resulting build) rather than changes to the OVIS/LDMS source code.


# Branches

## The Main Branch

The main development branch of the [OVIS/LDMS git repository](https://github.com/ovis-hpc/ovis) is named [OVIS-4](https://github.com/ovis-hpc/ovis/tree/OVIS-4).

For the most part, _OVIS-4_ is the also the only branch in use. However, from time to time release branches will be necessary to update older releases of OVIS/LDMS.

NOTE: In the future, the "OVIS-4" branch should be renamed to "main" to be more consistent with common practice.

## Release Branches

Release branches intended to generate releases should follow the following general pattern:

    b<major version>.<minor version>

For instance:

    b4.4

The expectation for a branch named "b4.4" is that all future versioned releases of the pattern _4.4.*_ will take place on this release branch.