##Podify
Follow [these instructions](https://github.com/inaka/swift_guidelines/wiki/How-To-Podify) to podify a repo.

##Gotchas
The following checklist must be fulfilled before publishing your pod:
- [ ] [Images in README](https://github.com/inaka/swift_guidelines/wiki/Cocoapods#Images-in-README)
- [ ] [Access Control](https://github.com/inaka/swift_guidelines/wiki/Cocoapods#Access-Control)
- [ ] [Versioning](https://github.com/inaka/swift_guidelines/wiki/Cocoapods###Versioning)

###Images in README
The library's `README.md` file will be rendered in [cocoadocs](http://cocoadocs.org/). 

When referencing images from it, use the following format; otherwise, they might not be rendered:
```
https://raw.githubusercontent.com/inaka/Jayme/master/Assets/logo.png
```

###Access Control
- Every API that needs to be exposed, must be marked as `open` (or `public`, [where it applies](https://developer.apple.com/library/content/documentation/Swift/Conceptual/Swift_Programming_Language/AccessControl.html)).
- Be aware that any _entity_ (variable, class, protocol, function, etc) works as `internal` by default, and hence, won't be available for outside usage.
- **TEST your library integration in other project**, as third party:
  - It's suggested that you use [Otec](https://github.com/inaka/Otec) for that.
  - If possible, raise a pull request integrating your library.

###Versioning
- Follow [Semantic Versioning 2.0.0](http://semver.org/).
- Before creating a tag (release) in your repo, check:
  - [ ] The `s.version` in your `.podspec` points to the tag you are about to create.
  - [ ] Your library has passed `pod lib lint` and `pod spec lint` successfully.
  - [ ] All your files, including documentation, are updated.
- If you need to delete a tag:
  - `git push --delete origin tagname`
