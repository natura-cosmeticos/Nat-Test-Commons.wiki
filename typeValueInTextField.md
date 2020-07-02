# typeValueInTextField

`fun typeValueInTextField(text: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): ViewAction`

Set a value to the EditText inside the [TextField][2].

Example usage:

```kotlin
onView(withId(R.id.the_textfield_id)).perform(typeValueInTextField("my text"))
```

### Parameters

`text` - the string to be set.

[1]: https://github.com/natura-cosmeticos/natds-android/blob/master/designsystem/src/main/kotlin/com/natura/android/textfield/TextField.kt