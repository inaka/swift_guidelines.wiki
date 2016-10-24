We use [SwiftLint](https://github.com/realm/SwiftLint) to lint our codebases.

To **install** it in your machine:
```shell
brew install swiftlint
```

To **configure** it, create a `.swiftlint.yml` at the root level of your repository, containing this:
```yaml
disabled_rules:
  - force_cast
  - force_try
  - line_length
  - todo
  - trailing_whitespace
  - statement_position
  - type_name
  - valid_docs
  - variable_name
exclude:
  - Pods
```
>⚠️ Make sure there is an *end of line* character at the end of the file.

To **run** it:
```shell
cd your_repo_location
swiftlint
```

You can also add this script under your project's build phases (add run script phase):
```shell
if which swiftlint >/dev/null; then
  swiftlint
else
  echo "warning: SwiftLint not installed, download from https://github.com/realm/SwiftLint"
fi
```
to get immediate feedback when building locally:
![Immediate Feedback](https://raw.githubusercontent.com/realm/SwiftLint/master/assets/screenshot.png)