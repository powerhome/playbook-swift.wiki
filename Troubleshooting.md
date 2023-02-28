# Common Errors and Solutions

## Error: Package dependencies will not resolve

**Solution:**
- In the left-hand sidebar, right click `Package Dependencies` -> `Resolve Package Versions`
<br />![Resolve_Package_Deps](https://user-images.githubusercontent.com/47684670/221899934-14fede24-7f99-4d8e-9759-27a9177e210a.png)

## Error: Build refuses to build

**Solution**
1. Navigate to the settings: `Xcode` -> `Settings`
2. Go to the Locations tab and click the small arrow under Derived Data:
![Derived_Data](https://user-images.githubusercontent.com/47684670/221901521-23a2c892-fc93-40dd-8d7e-59dfc82ac7cd.png)
3. A Finder window appears. Delete everything in this folder.
4. Resolve Package Dependencies if needed
5. Under the `Product` tab -> `Clean Build Folder`
<br /><img style="float: center;" src="https://user-images.githubusercontent.com/47684670/221901926-b7f02bda-3cab-45bb-a5f1-a68ee4dfb0f1.png" />
6. Attempt to rebuild