# KoinRule

`class KoinRule : TestRule`

A JUnit4 rule that starts and stops Koin instance between tests.

Example usage:

```kotlin
class MyActivityTest {

    @get:Rule
    val koinRule = KoinRule()

    @get:Rule
    val koinRuleWithModule = KoinRule(yourKoinModule)

    @get:Rule
    val koinRuleWithModuleList = KoinRule(listOf(koinModule1, koinModule2)
}
```

### Parameters

`injectedModuleList` - List of modules that can be injected at start (optional);

`injectedModule` - Module that can be injected at start (optional).

### Constructors

| Name | Summary |
|---|---|
| &lt;init&gt; | `KoinRule(injectedModule: Module)`<br>`KoinRule(injectedModuleList: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<Module> = listOf())` |
