## Center in parent
```kotlin
constraintLayout {
    backgroundColor = Color.YELLOW

    val button1 = button {
        id = View.generateViewId()
        text = "1"
    }

    constraints({
        parent - button1 - parent
    }, {
        parent - button1 - parent
    })
}
```
![Center in parent](https://user-images.githubusercontent.com/53058/34404056-42ed2b80-ebef-11e7-9443-747fd699ac61.png)

## With margin
```kotlin
constraintLayout {
    backgroundColor = Color.YELLOW

    val button1 = button {
        id = View.generateViewId()
        text = "1"
    }.lparams(width = matchConstraint)

    constraints({
        parent - button1[dip(50) to dip(50)] - parent
    }, {
        parent - button1[dip(100)]
    })
}
```
![With margin](https://user-images.githubusercontent.com/53058/34404291-2601cd2c-ebf0-11e7-8cad-9ac91cab1adf.png)