## Package net.natura.testcommons.rules

### Types

| Name | Summary |
|---|---|
| [CoroutinesRule][1] | A JUnit4 test rule to allow testing coroutines that use the main dispatcher. Without this you'd run into "java.lang.IllegalStateException: Module with the Main dispatcher had failed to initialize. For tests Dispatchers.setMain from kotlinx-coroutines-test module can be used"`class CoroutinesRule : TestRule` |
| [IntentsRule][2] | A JUnit4 rule that handles Espresso-Intents' init and release calls between tests.`class IntentsRule : TestRule` |
| [KoinRule][3] | A JUnit4 rule that starts and stops Koin instance between tests.`class KoinRule : TestRule` |

[1]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.rules.CoroutinesRule
[2]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.rules.IntentsRule
[3]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.rules.KoinRule
