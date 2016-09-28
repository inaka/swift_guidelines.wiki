> First of all, make sure you've read [Inaka's open source guidelines](https://github.com/inaka/guidelines/blob/master/OPEN-SOURCE.md).

##Checklist (Full Version)

Any Swift open source project must satisfy these items:

>💡 Create an issue in your repo, and use [this checklist](Open-Source-Checklist) as description.

###General Items
<details><summary>It has a Github repo</summary>
The repo address must match this format: https://github.com/inaka/ProjectName
</details>

<details><summary>It has an [Apache2 LICENSE](https://github.com/inaka/swift_guidelines/wiki/License) file</summary>
There must be a `LICENSE` file at the root level containing [this](License). Be aware of the copyright's year.
</details>

<details><summary>It has a clear and useful [README](https://github.com/inaka/swift_guidelines/wiki/README-Template) file</summary>
There must be a `README.md` file at the root level following [this template](README-Template).
</details>

<details><summary>It has a proper [.gitignore](https://github.com/inaka/swift_guidelines/wiki/.gitignore) file</summary>
Create a `.gitignore` file at the root level (or edit the existent one), and fill it with [this template](https://github.com/inaka/swift_guidelines/wiki/.gitignore) to prevent annoying files from being pushed.
</details>

<details><summary>It's available in [cocoapods](https://github.com/inaka/swift_guidelines/wiki/How-To-Podify)</summary>
Also, make sure your library's name does not already exist in [cocoapods](https://cocoapods.org/). If so, consider renaming it.
</details>

###Continuous Integration Items
<details><summary>It's hooked to HipChat rooms</summary>
The library should be hooked to the **iOS devs** room and the **open-source** public room.
</details>

<details><summary>It's hooked to [Travis CI](https://github.com/inaka/swift_guidelines/wiki/Travis-CI-Hook)</summary>
Follow [these instructions](Travis-CI-Hook) for further detail.
</details>

<details><summary>It's hooked to [Codecov](https://github.com/inaka/swift_guidelines/wiki/Codecov-Hook)</summary>
Follow [these instructions](Codecov-Hook) for further detail.
</details>


###Source Code Items
<details><summary>Code is [documented](https://developer.apple.com/library/content/documentation/Xcode/Reference/xcode_markup_formatting_ref/)</summary>
Each exposed API must have a proper markup documentation following [the official guidelines](https://developer.apple.com/library/content/documentation/Xcode/Reference/xcode_markup_formatting_ref/).
</details>

<details><summary>Code is tested</summary>
Aim for both unit tests and UI tests (if they apply), and remember that [100% coverage is a non-goal](https://jeremybytes.blogspot.com.ar/2016/08/code-coverage-should-not-be-goal.html).
</details>

<details><summary>Every source file uses the [Apache2 License Header](https://github.com/inaka/swift_guidelines/wiki/License-Header)</summary>
For every `.swift` file in the project, remove the default header, and replace it with the [Apache2 License Header](License-Header).
</details>

###Exhibition Items
<details><summary>There is a blog post about it</summary>
Contact [@Matias-Vera](https://github.com/Matias-Vera) for further information.
</details>

<details><summary>It's shared on social networks</summary>
Contact [@Matias-Vera](https://github.com/Matias-Vera) for further information.
</details>

<details><summary>It's shared on Reddit</summary>
Contact [@Matias-Vera](https://github.com/Matias-Vera) for further information.
</details>

<details><summary>It's shared on Hacker News</summary>
Contact [@Matias-Vera](https://github.com/Matias-Vera) for further information.
</details>

<details><summary>It has a landing page built in github pages</summary>
Contact [@Matias-Vera](https://github.com/Matias-Vera) for further information.
</details>


##Current Projects
- Current iOS open source projects are listed in [this spreadsheet](https://docs.google.com/a/inakanetworks.com/spreadsheets/d/12Dpm92lr0gruvUVkDS3Fz6yja68M7h8oiwDqTH-xwTY/edit?usp=sharing).