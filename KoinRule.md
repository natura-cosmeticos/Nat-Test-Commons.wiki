# KoinRule

`class KoinRule : TestRule`

A JUnit4 rule that starts and stops Koin instance between tests.

Example usage:

```kotlin
class MyActivityTest {

    @get:Rule
    val koinRule = KoinRule()
}
```