## Podify

Follow [these instructions](https://github.com/inaka/swift_guidelines/wiki/How-To-Podify) to podify a repo.

### Gotchas

The following checklist must be fulfilled before publishing your pod:
- [ ] [Images in README are referenced correctly](https://github.com/inaka/swift_guidelines/wiki/Cocoapods#images-in-readme)
- [ ] [Access control is correct](https://github.com/inaka/swift_guidelines/wiki/Cocoapods#access-control)
- [ ] [The library works correctly as a third party](https://github.com/inaka/swift_guidelines/wiki/Cocoapods#integration-as-third-party)
- [ ] [Versioning is properly done](https://github.com/inaka/swift_guidelines/wiki/Cocoapods#versioning)


### Images in README

The library's `README.md` file will be rendered in [cocoadocs](http://cocoadocs.org/). 

When referencing images from it, use the following format; otherwise, they might not be rendered:
```
https://raw.githubusercontent.com/inaka/Jayme/master/Assets/logo.png
```

### Access Control

- Every API that needs to be exposed, must be marked as `open` (or `public`, [where it applies](https://developer.apple.com/library/content/documentation/Swift/Conceptual/Swift_Programming_Language/AccessControl.html)).
- Be aware that any _entity_ (variable, class, protocol, function, etc) works as `internal` by default, and hence, won't be available for outside usage.

### Integration As Third Party

The library must be tested as a third party integration in other project, exposing, at least some, of its usage:
  - If possible, use [Otec](https://github.com/inaka/Otec) for that.
    - Raise a pull request integrating your library.

### Versioning

- Follow [Semantic Versioning 2.0.0](http://semver.org/).
- Before creating a tag (release) in your repo, check:
  - [ ] The `s.version` in your `.podspec` points to the tag you are about to create.
  - [ ] Your library has passed `pod lib lint` and `pod spec lint` successfully.
  - [ ] All your files, including documentation, are updated.
- If you need to delete a tag:
  - `git push --delete origin tagname`
