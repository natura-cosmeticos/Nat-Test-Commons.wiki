# InstantTaskExecutorExtension

`class InstantTaskExecutorExtension : BeforeEachCallback, AfterEachCallback`

A JUnit 5 extension that swaps the background executor used by the Architecture Components with
a different one which executes each task synchronously.

Example usage:

```kotlin
@ExtendWith(InstantTaskExecutorExtension::class)
class MyViewModelTest {
}
```