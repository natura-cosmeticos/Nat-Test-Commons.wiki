# hasValueInTextField

`fun hasValueInTextField(expectedText: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): ViewAssertion`

Checks if the [TextField][1] has a given text.

Example usage:

```kotlin
onView(withId(R.id.the_textfield_id)).check(hasValueInTextField("my text"))
```

### Parameters

`expectedText` - The text that is expected to be displayed as content.

[1]: https://github.com/natura-cosmeticos/natds-android/blob/master/designsystem/src/main/kotlin/com/natura/android/textfield/TextField.kt