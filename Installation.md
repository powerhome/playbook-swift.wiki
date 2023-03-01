# Installation

## Swift Package Manager

1. In Xcode, select `File` -> `Add Packages`
2. In the popup, search for `git@github.com:powerhome/playbook-apple.git` and click `Add Package`
![Package](https://user-images.githubusercontent.com/47684670/222211369-635ef150-706c-4ab2-93c8-df97ba5cd0db.png)
3. After Playbook and its associated Package Dependencies finishing installing, in the left-hand sidebar, right click `Package Dependencies` -> `Resolve Package Versions`

## Using Playbook Swift

1. In your Swift view file, at the top, `import Playbook`
2. Use the desired kits
3. Rebuild the project

## Note: YAML Configuration Files

- You may need to add the package like so:

```
packages:
  Playbook:
    url: git@github.com:powerhome/playbook-apple.git
    version x.x.x // Where x.x.x is the desired version
```