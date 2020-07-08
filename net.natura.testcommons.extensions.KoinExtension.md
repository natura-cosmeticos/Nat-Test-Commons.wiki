# KoinExtension

`class KoinExtension : BeforeEachCallback, AfterEachCallback`

A JUnit5 extension that starts and stops Koin instance between tests.

Example usage:

Static call

``` kotlin
class MyTest {
    companion object {
        @JvmField
        @RegisterExtension
        val koinExtension = KoinExtension(yourKoinModule)
    }
}
```

Dynamic call:

``` kotlin
class MyTest {
    @JvmField
    @RegisterExtension
    val koinExtension = KoinExtension(yourKoinModule)
}
```

When no parameters are needed:

``` kotlin
@ExtendWith(KoinExtension::class)
class MyTest {
}
```

### Parameters

`injectedModule` - Module that can be injected at start (optional).