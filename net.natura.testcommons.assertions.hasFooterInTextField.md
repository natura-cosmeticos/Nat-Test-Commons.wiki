# hasFooterInTextField

`fun hasFooterInTextField(expectedText: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): ViewAssertion`

Checks if the TextField has a given text as footer.

Example usage:

```kotlin
onView(withId(R.id.the_textfield_id)).check(hasFooterInTextField("my footer message"))
```

### Parameters

`expectedText` - The text that is expected to be displayed as footer message.