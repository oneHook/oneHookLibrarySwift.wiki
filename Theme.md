To customize UI components comes with this library as well as making your own Dimensions/Fonts/Color management easier, `Theme` is introduced 

`Theme` is a protocol that provides a minimum/basic set of dimensions/fonts/colors

By default, `DefaultTheme` will be used, if you would like to provide your own set of values, you can either implement `ThemeProtocol` or extend `DefaultTheme`, and in your `AppDelete` or `SceneDelegate` do 

```
let theme = MyTheme()
Theme.current = theme
```

now you can use

`Dimens.marginLarge`
`Dimens.standardCornerRadius`
`Fonts.fontSizeSmall`
`UIColor.dividerColor` 

to access all the proper values

