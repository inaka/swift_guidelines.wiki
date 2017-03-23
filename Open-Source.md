>🖐 First of all, **make sure you've read [Inaka's open-source guidelines](https://github.com/inaka/guidelines/blob/master/OPEN-SOURCE.md)**.

# Checklist

The following items must be satisfied for any Swift open source project.

> 💡 Use [this reduced checklist](Open-Source-Checklist) for your github issues.

> ⚠️ Ask any [ops](https://github.com/orgs/inaka/teams/ops) person for admin privileges on your project.

### General Items

<details><summary>It has a Github repo</summary>
The repo address must match this format: https://github.com/inaka/ProjectName
</details>

<details><summary>It has a proper [.gitignore](https://github.com/inaka/swift_guidelines/wiki/.gitignore) file</summary>
Create a `.gitignore` file at the root level (or edit the existent one), and fill it with what's in the link in order to prevent unnecessary files from living in the repo.
</details>

<details><summary>It has an [Apache2 LICENSE](https://github.com/inaka/swift_guidelines/wiki/License) file</summary>
There must be a `LICENSE` file at the root level containing what's in the link. Be aware of the copyright's year: Set it to the current one.
</details>

<details><summary>It has a clear and useful [README](https://github.com/inaka/swift_guidelines/wiki/README-Template) file</summary>
There must be a `README.md` file at the root level whose content must be filled using the template from the link, in order to guarantee a minimum of quality.
</details>

<details><summary>Its files and folders are [properly organized](https://github.com/inaka/swift_guidelines/wiki/Project-Organization).</summary>
A minimal folders' organization is needed for helping cocoapods fetch only the required files. It also avoids conflicts and helps users find relevant information quickly.
</details>

<details><summary>It's available in [cocoapods](https://github.com/inaka/swift_guidelines/wiki/Cocoapods)</summary>
Cocoapods is the most popular dependency manager for Swift projects. In order to reach a considerable audience, the library must have cocoapods support. Besides, users will find the library easier to install. First, make sure your library's name does not already exist in [the index](https://cocoapods.org/). If so, consider renaming it.
</details>

### Source Code Items

<details><summary>Code is [documented](https://developer.apple.com/library/content/documentation/Xcode/Reference/xcode_markup_formatting_ref/)</summary>
Each exposed API must have a proper markup documentation following the guidelines from the above link. Why document code? There are lots of articles out there explaining why.
</details>

<details><summary>Code is tested</summary>
Aim for both unit tests and UI tests (if they apply), and remember that [100% coverage is a non-goal](https://jeremybytes.blogspot.com.ar/2016/08/code-coverage-should-not-be-goal.html). Why test code? There are lots of articles out there explaining why.
</details>

<details><summary>Code is [linted](https://github.com/inaka/swift_guidelines/wiki/Code-Linting)</summary>
Why linting our code? **CONVENTION:** Defining and sticking with a style guide helps reduce the amount of decisions that developers need to make when writing code, helping to keep their focus on logic, not semantics and formatting. **CONSISTENCY:** When every line of code is written in the same style, the whole codebase becomes easier to read, understand and de-bug. It also helps prevent areas of the codebase from being “owned” by one person's unique style vs. the team. **PROFESSIONALISM:** A clean codebase is a reflection of a cohesive team. It gives the impression of a team working well together towards a common goal, rather than individual developers working independently.
</details>

<details><summary>Every source file uses the [Apache2 License Header](https://github.com/inaka/swift_guidelines/wiki/License-Header)</summary>
For every `.swift` file in the project, remove the default header, and replace it with the [Apache2 License Header](License-Header).
</details>

### Continuous Integration Items

<details><summary>It's hooked to HipChat rooms</summary>
The repo must be hooked to our usual HipChat rooms. Ask those rooms' owners to configure the corresponding webhooks in your repo.
</details>

<details><summary>It's hooked to [Travis CI](https://github.com/inaka/swift_guidelines/wiki/Travis-CI-Hook)</summary>
Travis CI provides continuous integration support for free, for public repos. Having a CI method helps catch builds that fail or whose tests don't pass, and hence, are not ready to production yet.
</details>

<details><summary>It's hooked to [Codecov](https://github.com/inaka/swift_guidelines/wiki/Codecov-Hook)</summary>
Having a code coverage report tool helps maintainers catch parts of the code that aren't covered by tests. Moreover, it gives users a quick report on how much of the code is covered by tests.
</details>

<details><summary>It's hooked to Hound</summary>
TBD
</details>

### Exhibition Items

<details><summary>There is a [blog post](http://inaka.net/blog/) about it</summary>
Contact any [blog maintainer](https://github.com/orgs/inaka/teams/blog-maintainers) for further information.
</details>

<details><summary>It's shared on social networks</summary>
Contact any [blog maintainer](https://github.com/orgs/inaka/teams/blog-maintainers) for further information.
</details>

<details><summary>It's shared on [Reddit](https://www.reddit.com/)</summary>
Contact any [blog maintainer](https://github.com/orgs/inaka/teams/blog-maintainers) for further information.
</details>

<details><summary>It's shared on [Hacker News](https://news.ycombinator.com/)</summary>
Contact any [blog maintainer](https://github.com/orgs/inaka/teams/blog-maintainers) for further information.
</details>

# Current Projects

Our current open-source projects can be seen [here](https://inaka.github.io).