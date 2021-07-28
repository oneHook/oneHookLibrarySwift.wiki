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
