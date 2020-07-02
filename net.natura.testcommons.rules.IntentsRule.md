# IntentsRule

`class IntentsRule : TestRule`

A JUnit4 rule that handles Espresso-Intents' init and release calls between tests.

Example usage:

```kotlin
class MyActivityTest {

    @get:Rule
    val intentsRule = IntentsRule()
}
```