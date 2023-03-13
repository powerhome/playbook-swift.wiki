In addition to the default linting rules, Playbook Swift enforces a indentation width of 2 spaces.

* [SwiftLint](https://github.com/realm/SwiftLint), within the `.swiftlint.yml` file, enforces the `indentation_width: 2` rule
  * View all enforced rules via `swiftlint rules` in your Terminal
* [SwiftFormat](https://github.com/nicklockwood/SwiftFormat), within the `.swiftformat` file, only allows the `indent` rule and sets it to `--indent 2`
  * To run SwiftFormat manually, use the plugin:
    * Right click `playbook-apple` (to be renamed `playbook-swift`) in the Project Navigator
    * Click SwiftFormatPlugin
<br />![SwiftFormatPlugin](https://user-images.githubusercontent.com/47684670/224753590-60fb42e5-b539-4316-a7b2-eb5047c1e626.png)
    * Click Run
<br />![Run](https://user-images.githubusercontent.com/47684670/224754429-22ea21b6-5069-42cc-9bf6-a555c4c227d9.png)

These rules will also be enforced before you commit via [pre-commit](https://pre-commit.com/).

* After installing pre-commit via `brew install pre-commit && pre-commit install`, the first time you try to commit, it will take some time to install the hooks:
<br /><br />![pre-commit First Time](https://user-images.githubusercontent.com/47684670/224755482-cf02278b-70bc-4367-a681-ffa73d7b5e9f.png)


* pre-commit will check for several rules and auto-corrects any violations. You will have to commit again if it finds an error. In the example below, one file did not have proper indentation which SwiftFormat detected and corrected:
<br /><br />![SwiftFormatFailure](https://user-images.githubusercontent.com/47684670/224757989-1793b173-7701-4a04-8706-c9f1ebe3f7f0.png)
