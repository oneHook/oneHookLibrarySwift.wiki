### Kotlin Style Code
Are you tired of write code like this?

```
var a = something()
a.value1 = 5
a.value2 = 6
a.value3 = 7
```

Me too!

Inspired by Kotlin now you can do this

```
var a = something().apply {
    $0.value1 = 5
    $0.value2 = 6
    $0.value3 = 7
}
```

or

```
var a = something()
a.also {
    $0.value1 = 5
    $0.value2 = 6
    $0.value3 = 7
}
```

this enable us to better group code like this

```
let label = UILabel().apply {
   $0.font = ...
   $0.text = ...
}
```
