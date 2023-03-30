# Swift Package Manager

1. In Xcode, select `File` -> `Add Packages`
2. In the popup, search for `git@github.com:powerhome/PlaybookSwift.git` and click `Add Package`
<br /><br />![Package](https://user-images.githubusercontent.com/47684670/228916745-2d99f409-ac08-41de-81db-3bb931aff5ab.png)

3. After Playbook and its associated Package Dependencies finishing installing, in the left-hand sidebar, right click `Package Dependencies` -> `Resolve Package Versions`

# Using Playbook Swift

1. In your Swift view file, at the top, `import Playbook`
2. Use the desired kits
3. Rebuild the project

# Note: YAML Configuration Files

- You may need to add the package like so:

```
packages:
  Playbook:
    url: git@github.com:powerhome/PlaybookSwift.git
    version x.x.x // Where x.x.x is the desired version
```