# Branches

## The Main Branch

The main development branch of the [OVIS/LDMS git repository](https://github.com/ovis-hpc/ovis) is named [OVIS-4](https://github.com/ovis-hpc/ovis/tree/OVIS-4).

For the most part, _OVIS-4_ is the also the only branch in use. However, from time to time release branches will be necessary to update older releases of OVIS/LDMS. (In the future, the OVIS-4 branch may be renamed to _main_ to be more consistent with common practice.)

## Release Branches

Release branches intended to generate releases should follow the following general pattern:

    b<major version>.<minor version>

For instance:

    b4.4

The expectation for a branch named "b4.4" is that all future versioned releases of the pattern _4.4.*_ will take place on this release branch.