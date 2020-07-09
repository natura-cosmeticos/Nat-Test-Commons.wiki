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
    val koinExtension = KoinExtension(listOf(koinModule1, koinModule2))
}
```

When no parameters are needed:

``` kotlin
@ExtendWith(KoinExtension::class)
class MyTest {
}
```

### Parameters

`injectedModuleList` - List of modules that can be injected at start (optional);

`injectedModule` - Module that can be injected at start (optional).

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `KoinExtension(injectedModule: Module)`<br>`KoinExtension(injectedModuleList: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<Module> = listOf())` |
