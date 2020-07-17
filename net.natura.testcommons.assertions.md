## Package net.natura.testcommons.assertions

### Functions

| Name | Summary |
|---|---|
| [expansionPanelIsCollapsed][4] | Checks if the [ExpansionPanel][6] is collapsed.`fun expansionPanelIsCollapsed(): ViewAssertion` |
| [expansionPanelIsExpanded][5] | Checks if the [ExpansionPanel][6] is expanded.`fun expansionPanelIsExpanded(): ViewAssertion` |
| [hasErrorInTextField][1] | Checks if the [TextField][7] is in error state and displays a given error.`fun hasErrorInTextField(expectedText: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): ViewAssertion` |
| [hasFooterInTextField][2] | Checks if the [TextField][7] has a given text as footer.`fun hasFooterInTextField(expectedText: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): ViewAssertion` |
| [hasValueInTextField][3] | Checks if the [TextField][7] has a given text.`fun hasValueInTextField(expectedText: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): ViewAssertion` |


[1]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.assertions.hasErrorInTextField
[2]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.assertions.hasFooterInTextField
[3]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.assertions.hasValueInTextField
[4]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.assertions.expansionPanelIsCollapsed
[5]: https://github.com/natura-cosmeticos/Nat-Test-Commons/wiki/net.natura.testcommons.assertions.expansionPanelIsExpanded
[6]: https://github.com/natura-cosmeticos/natds-android/blob/master/designsystem/src/main/kotlin/com/natura/android/expansionPanel/ExpansionPanel.kt
[7]: https://github.com/natura-cosmeticos/natds-android/blob/master/designsystem/src/main/kotlin/com/natura/android/textfield/TextField.kt