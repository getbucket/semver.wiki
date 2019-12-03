```csharp
var versionParser = new VersionParser();
var require = versionParser.ParseConstraints("^1.0 || ^3.0");
var provide = versionParser.ParseConstraints("=1.2");
require.Matches(provide); // true
require.Matches(new Constraint("=", "3.3")); // true
```

## Tilde Range (~)

Tilde(~) constrains the compatible version, `~1.2` means: `>= 1.2.0-dev <2.0.0-dev`, and `~1.2.0` is constrained to: `>= 1.2.0-dev <1.3.0-dev`. This constraint is very useful for projects that strictly implement [semver version](https://semver.org/).

Here are some examples of constraints and the corresponding results:

| Constraints  | Results | Notes |
| ---- | ---- | ---- |
| `~1.2-beta` | `>=1.2.0-beta <2.0.0-dev` | Compatible with minor versions |
| `~1.2.2-stable` | `>=1.2.2 <1.3.0-dev` | Compatible with patch versions |
| `~201905.0` | `>=201905.0-dev <201906.0-dev` | Correct handling for calver calendar version as well |

## Caret Range (^)

Caret(^) is more loose than `Tilde`. It insists on being close to the semantic version, which will allow all compatibility updates. For example: `^1.2.3` means: `> = 1.2.3-dev <2.0.0-dev` because incompatible updates will not occur before version 2.0.

In practical writing constraints, Caret is the most recommended operator, and it will have the highest operability.

| Constraints | Results | Notes |
| ---- | ---- | ---- |
| `^1.2-beta` | `>= 1.2.0-beta <2.0.0-dev` | Compatible minor version |
| `^1.2.2-stable` | `>= 1.2.2 <2.0.0-dev` | The patch version will also be converted to the next major version |
| `^201905.158` | `>= 201905.158-dev <201906.0-dev` | Also works correctly for calver calendar version |

## Wildcard (*)

`X` allows wildcarding all versions within the specified version range. For example: `1.2.*` Means: `>= 1.2.0-dev <1.3.0-dev`

Wildcards allowed: `X`,`x`,`*`

## Hyphen (-)

Hyphen(-) hyphen specifies the version to the left of greater than or equal to (>=) and the version to the right of less than or equal to (<=). For example: `1.0-2.0` means:`>= 1.0.0-dev <2.1.0-dev`, while `1.0.0-2.0.0` is equivalent to:`>= 1.0.0-dev <=2.0.0-dev` (note that `<=`)

## Basic comparison

Basic comparison allows the use of: `>`, `<`, `> =`, `<=`, `!=` To constrain the version.

For example: `>= 1.2` means: `>= 1.2.0-dev`

> Care needs to be taken when using unbounded range constraints to avoid breaking backward compatibility. It is recommended to use Caret Range for constraints.

## Exact constraint

Filling in a constraint directly with a version without applying any other manipulation characters allows the use of a precise version constraint. For example: `1.2.0`, which means that only the 1.2.0 version can be installed

## AND (OR) or (OR) operation

The version parser allows `AND` operation, using spaces: ` ` or `,` .

For example: `>= 1.0 <1.1 || > = 1.2` means:` (>= 1.0.0-dev and <1.1.0-dev) or (>= 1.2.0-dev) `

`` `csharp
^ 1.2! = 1.5 || ^ 3.0 //(>= 1.2.0-dev and <2.0.0-dev and != 1.5.0) || (>= 3.0.0-dev <4.0.0-dev)
`` `

The AND operation is valid for all comparison operators:

-Exactconstraints
-Basic Comparators
-X Range
-Caret Range
-Tilde Range

## Stability constraint

It is allowed to use `@` to establish stability constraints when performing basic comparisons. Effective stability constraints are: `stable`,` RC`, `beta`,` alpha`, `dev`. For example: `>= 1.2.0@alpha`

It is also allowed to use the `-stability flag` to establish stability requirements when performing other comparisons (including basic comparisons), such as: `^1.2.0-beta`

If the constraints you use do not explicitly define stability, the default stability strategy will be used: `-dev` or `-stable`, depending on the operator used. If you want constraints to use the stable version you need to display the declaration yourself

## Branch

If you want the constraint to be a branch rather than a version tag, then you need to use the special prefix `dev-*` to point the constraint to the specified branch.

When the branch looks like a version name, we need to clarify that we are using the branch instead of the version name, for example: `v1`, which is that we can add a `-dev` suffix to indicate that this is a branch.