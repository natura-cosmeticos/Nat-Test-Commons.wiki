## Package net.natura.testcommons.extensions

### Types

| Name | Summary |
|---|---|
| [CoroutinesTestExtension][1] | A JUnit5 test extension to allow testing coroutines that use the main dispatcher. Without this you'd run into "java.lang.IllegalStateException: Module with the Main dispatcher had failed to initialize. For tests Dispatchers.setMain from kotlinx-coroutines-test module can be used"`class CoroutinesTestExtension : BeforeEachCallback, AfterEachCallback` |
| [InstantTaskExecutorExtension][2] | A JUnit 5 extension that swaps the background executor used by the Architecture Components with a different one which executes each task synchronously.`class InstantTaskExecutorExtension : BeforeEachCallback, AfterEachCallback` |
| [KoinExtension][3] | A JUnit5 extension that starts and stops Koin instance between tests.`class KoinExtension : BeforeEachCallback, AfterEachCallback` |

[1]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.extensions.CoroutinesExtension
[2]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.extensions.InstantTaskExecutorExtension
[3]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.extensions.KoinExtension