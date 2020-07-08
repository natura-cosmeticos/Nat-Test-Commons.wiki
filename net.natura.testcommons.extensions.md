## Package net.natura.testcommons.extensions

### Types

| Name | Summary |
|---|---|
| [InstantTaskExecutorExtension][1] | A JUnit 5 extension that swaps the background executor used by the Architecture Components with a different one which executes each task synchronously.`class InstantTaskExecutorExtension : BeforeEachCallback, AfterEachCallback` |
| [KoinExtension][2] | A JUnit5 extension that starts and stops Koin instance between tests.`class KoinExtension : BeforeEachCallback, AfterEachCallback` |

[1]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.extensions.InstantTaskExecutorExtension
[2]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.extensions.KoinExtension