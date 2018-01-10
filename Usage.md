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
        parent - dip(50) % button1 % dip(50) - parent
    }, {
        parent - dip(100) % button1
    })
}
```
![With margin](https://user-images.githubusercontent.com/53058/34404291-2601cd2c-ebf0-11e7-8cad-9ac91cab1adf.png)

## Packed chain and align with bottom
```kotlin
constraintLayout {
    backgroundColor = Color.CYAN

    val button1 = button {
        id = View.generateViewId()
        text = "1"
    }
    val button2 = button {
        id = View.generateViewId()
        text = "2"
    }
    val button3 = button {
        id = View.generateViewId()
        text = "3"
    }
    constraints({
        parent - chainPacked(button1, button2, button3).alignTail() - parent
    }, {
        parent - button1 - parent
    })
}
```
![example3](https://user-images.githubusercontent.com/53058/34405403-8b41fa44-ebf6-11e7-92a5-19264952b6de.png)