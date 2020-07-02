# withDrawable

`fun withDrawable(@DrawableRes id: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): TypeSafeMatcher<`[`View`](https://developer.android.com/reference/android/view/View.html)`>`

Checks if the view is displaying a given drawable.

Example usage:

```kotlin
onView(withId(R.id.the_imageview)).check(matches(withDrawable(R.drawable.my_drawable)))
```

### Parameters

`id` - The drawable's resource id