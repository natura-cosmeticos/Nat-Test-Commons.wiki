# hasErrorInTextField

`fun hasErrorInTextField(expectedText: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): ViewAssertion`

Checks if the [TextField][1] is in error state and displays a given error.

Example usage:

```kotlin
onView(withId(R.id.the_textfield_id)).check(hasErrorInTextField("my error message"))
```

### Parameters

`expectedText` - The text that is expected to be displayed as error message.

[1]: https://github.com/natura-cosmeticos/natds-android/blob/master/designsystem/src/main/kotlin/com/natura/android/textfield/TextField.kt