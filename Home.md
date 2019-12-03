# Bucket version parser

This is Bucket's implementation of [Semver version](https://semver.org) (main) and [Calendar version](https://calver.org/) control, and provides additional constraints on this basis And verified support.

## Feature

- `Semantic version`: support based on [Semver](https://semver.org) semantic version implementation
- `Calendar Version`: also compatible with [Calendar](https://calver.org/) Calendar version support
- `Standard version`: (major, minor, patch, revision) parsing support (for Microsoft rules)
- `Version Constrainer`: Allows to establish a version constraint and get whether the versions match
- `Stability Control`: Allows to establish minimum version stability (Minimum Stability) version control
- `Major Version Wildcard`: Added support for `Tilde` (^) and `Caret` (~)
- `AND/OR`: For version matching, it allows complex version constraints established by AND (`AND`) or (`OR`)
- `Special Version`: In addition to the regular version, it is allowed to use branch names starting with `dev-` as special branch constraints.
- `Wild Version`: Allows you to use `-` to link different version ranges, and to build wild versions via `*`.


