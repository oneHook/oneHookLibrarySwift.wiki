## Overview

Inspired by SwiftUI/Android, this UI building framework makes UI building faster and easier with the help of low level `UIKit` APIs

For example, assume you are trying to make a `UITableViewCell` rendering the following

![](https://github.com/oneHook/oneHookLibrarySwift/blob/release/Wiki/cell_example.png)

Here is the code snippet that can give you such UI, you don't really need any `layoutSubviews` you don't have to worry about how many lines does the text have, it just works

```
contentView.addSubview(linearlayout.apply {
    $0.orientation = .horizontal
    $0.paddingStart = Dimens.marginLarge
    $0.paddingEnd = Dimens.marginLarge
    $0.paddingTop = Dimens.marginMedium
    $0.paddingBottom = Dimens.marginMedium
    $0.addSubview(stackLayout.apply {
         $0.orientation = .vertical
         $0.layoutWeight = 1
         $0.layoutGravity = .centerVertical
         $0.marginEnd = Dimens.marginMedium
         $0.addSubview(titleLabel.apply {
              $0.layoutGravity = .fillHorizontal
         })
         $0.addSubview(subtitleLabel.apply {
               $0.layoutGravity = .fillHorizontal
               $0.numberOfLines = 0
         })
     })
     $0.addSubview(selectionView)
})
```

If you are not familiar with `LinearLayout` `FrameLayout` `StackLayout` `GridLayout`, you can check out Android tutorial or look at more SwiftUI tutorial

## Important Notes

### To use this layout system, it requires you to have basic knowledge of Android or Swift UI

### This UI Building/Layout system only works with UI components that 

* extends from `BaseView` `BaseControl`
* Any UI components provided by this library
* Third-party UI components that have `LayoutParams` support, you can easily add support for any third-party UI components to work with this layout system by providing a `LayoutParams` instance and override `sizeThatFits`, a good example to look at is `EDActivityIndicator`
 
