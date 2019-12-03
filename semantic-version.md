```csharp
var versionParser = new VersionParser();
var require = versionParser.ParseConstraints("^1.0 || ^3.0");
var provide = versionParser.ParseConstraints("=1.2");
require.Matches(provide); // true
require.Matches(new Constraint("=", "3.3")); // true
```

## Tilde Range (~)

Tilde(~) constrains the compatible version, `~1.2` means:`>= 1.2.0-dev <2.0.0-dev`, and `~1.2.0` is constrained to:`>= 1.2.0-dev <1.3.0-dev`. This constraint is very useful for projects that strictly implement [semver version](https://semver.org/).

Here are some examples of constraints and the corresponding results:

| Constraints  | Results | Notes |
| ---- | ---- | ---- |
| `~1.2-beta` | `>=1.2.0-beta <2.0.0-dev` | Compatible with minor versions |
| `~1.2.2-stable` | `>=1.2.2 <1.3.0-dev` | Compatible with patch versions |
| `~201905.0` | `>=201905.0-dev <201906.0-dev` | Correct handling for calver calendar version as well |

## Caret Range (^)

Caret(^) is more loose than `Tilde`. It insists on being close to the semantic version, which will allow all compatibility updates. For example: `^1.2.3` means:`> = 1.2.3-dev <2.0.0-dev` because incompatible updates will not occur before version 2.0.

In practical writing constraints, Caret is the most recommended operator, and it will have the highest operability.

| Constraints | Results | Notes |
| ---- | ---- | ---- |
| `^1.2-beta` | `>= 1.2.0-beta <2.0.0-dev` | Compatible minor version |
| `^1.2.2-stable` | `>= 1.2.2 <2.0.0-dev` | The patch version will also be converted to the next major version |
| `^201905.158` | `>= 201905.158-dev <201906.0-dev` | Also works correctly for calver calendar version |