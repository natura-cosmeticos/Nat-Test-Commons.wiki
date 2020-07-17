# expansionPanelIsExpanded

`fun expansionPanelIsExpanded(): ViewAssertion`

Checks if the [ExpansionPanel][1] is expanded.

Example usage:

```
onView(withId(R.id.the_expansionpanel_id)).check(expansionPanelIsExpanded())
```

[1]: https://github.com/natura-cosmeticos/natds-android/blob/master/designsystem/src/main/kotlin/com/natura/android/expansionPanel/ExpansionPanel.kt