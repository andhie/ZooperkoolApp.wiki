# android:windowBackground
By default, Android reads the `Activity`'s theme declared in the `AndroidManifest.xml`. Android will use the `android:windowBackground` attribute to display the initial background even before your `Activity` `onCreate()` is called. This gives a illusion that your app loads fast.

However, if your content has different color than `android:windowBackground`, user will experience a sudden change.

| Before content loaded | After content loaded |
|-----------------------|----------------------|
|<img src="https://raw.githubusercontent.com/andhie/ZooperkoolApp/master/screenshot/bg-dark.png" width="250" alt="Initial load dark background"> |<img src="https://raw.githubusercontent.com/andhie/ZooperkoolApp/master/screenshot/base.png" width="250" alt="Content loaded bg has different color"> |

# Theming Window background

In the res/value/styles.xml, create a new theme by inheriting existing app theme. Override the `android:windowBackground` attribute with appropriate values.

_Note: AppTheme.Login has implicit inheritance from AppTheme_
```xml
<!-- res/value/styles.xml -->
<style name="AppTheme.Login">
    <item name="android:windowBackground">@color/colorPrimaryDark</item>
</style>
```

Next, assign this new Login theme your `Activity` in `AndroidManifest.xml`
```xml
<activity
    android:name=".LoginActivity"
    android:theme="@style/AppTheme.Login">
    ...
```

Now LoginActivity will use the AppTheme.Login theme instead of the application level `android:theme`. Build the app and run again.

| Before content loaded | After content loaded |
|-----------------------|----------------------|
|<img src="https://raw.githubusercontent.com/andhie/ZooperkoolApp/master/screenshot/bg-themed.png" width="250" alt="Initial load themed background"> |<img src="https://raw.githubusercontent.com/andhie/ZooperkoolApp/master/screenshot/base.png" width="250" alt="Content loaded bg has different color"> |

# Reducing Overdraw
When the background color you wanted is different than existing, a common workaround/hack is to add an `android:background` on your root view to coverup the window background.

```xml
<!-- res/layout/activity_login.xml -->
<ScrollView 
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/colorPrimaryDark"
    ... />
```

While this is an easy way to achieve what you need, this causes a performance problem, Overdraw.

Watch [Android Performance Patterns: Understanding Overdraw](https://goo.gl/4ljTWN) for more info. #perfmatters

Since we already themed our windowBackground, we can remove the `android:background` attribute from the `ScrollView`, indirectly reducing Overdraw

# Scenario
Here are some example of scenarios that you can use `android:windowBackground` to your advantage

1. A Splashscreen
2. A Light themed app that allow viewing photos in fullscreen mode (usually dark background)
3. Screens where you use PNG/JPG image as background (provide multiple density or you will get OutOfMemory)
4. App background color that is different than default
