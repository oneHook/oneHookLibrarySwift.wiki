### Assets Script

Are you tired of getting assets/strings like this?

```
UIImage(named: "xxx")
NSLocalizedString("xxx", comment: "xxx")
```

Remember that time you wasted 2 hours on a spelling error? No? Ok fine, shame on you

now with the asserts script, once you set it up in build phase, it will generate swift code that does all that for you, now you only do 

```
UIImage(named: R.Images.xxx)
R.Strings.xxx
```

### Instruction

1. install [Python3](https://www.python.org/downloads/)
2. Create a new file and define a empty class R
3. Add a new run script to your target and use the following, replace the path with your own
4. Just run, code will be auto generated

```
COLOR_SCRIPT_LOCATION="${SRCROOT}/oneHookLibrary/Script/color_assets_script.py"
COLOR_ASSET_LOCATION="${SRCROOT}/Sample/Assets/Colors.xcassets"
DARK_COLOR_ASSET_LOCATION="${SRCROOT}/Sample/Assets/Colors.xcassets/DarkMode"
COLOR_CLASS_LOCATION="${SRCROOT}/Sample/Assets"

python3 ${COLOR_SCRIPT_LOCATION} ${COLOR_ASSET_LOCATION} ${DARK_COLOR_ASSET_LOCATION} ${COLOR_CLASS_LOCATION}

IMAGE_SCRIPT_LOCATION="${SRCROOT}/oneHookLibrary/Script/assets_script.py"
IMAGE_ASSETS_LOCATION="${SRCROOT}/Sample/Assets/Assets.xcassets"
IMAGE_CLASS_LOCATION="${SRCROOT}/Sample/Assets/ImageAssets.swift Image"

python3 ${IMAGE_SCRIPT_LOCATION} ${IMAGE_ASSETS_LOCATION} ${IMAGE_CLASS_LOCATION}
```