# Widget Styles
AppCompat implements lots of Material Design styled UI Widgets through the Widget.AppCompat.* styles.
Refer to the official [Android Documentation](https://goo.gl/nUyOjB) for the complete list of styles in AppCompat.

By default, `Button` uses Widget.AppCompat.Button style. AppCompat provides a few `Button` styles that can be used.


| Style | Description |
|-------|-------------|
| Widget.AppCompat.Button |  Default button style
| Widget.AppCompat.Button.Borderless | Borderless ink button
| Widget.AppCompat.Button.Borderless.Colored | Colored borderless ink button
| Widget.AppCompat.Button.Colored | Colored bordered ink button
| Widget.AppCompat.Button.Small | Small bordered ink button

Pick a style and apply it on a View using the `style` attribute
```xml
<!-- res/layout/activity_login.xml -->
<Button
    android:id="@+id/login"
    style="@style/Widget.AppCompat.Button.Colored"
    ... />
```

The end result  
![Dark theme colored button](https://raw.githubusercontent.com/andhie/ZooperkoolApp/master/screenshot/colored-dark.png)

# Changing Button Theme
For those who thinks the black text looks weird on the colored button and wanted to try a white text. It can be done easily using ThemeOverlays. This would also change the pressed state color accordingly

```xml
<!-- res/layout/activity_login.xml -->
<Button
    android:id="@+id/login"
    style="@style/Widget.AppCompat.Button.Colored"
    android:theme="@style/ThemeOverlay.AppCompat.Light"
    ... />
```

![Light theme colored button](https://raw.githubusercontent.com/andhie/ZooperkoolApp/master/screenshot/colored-white.png)

## Text Readability
In order for test to be readable comfortably and for accessibility purpose, it is recommended to have a background to text color contrast ratio of >3.0 (higher value the better).

Given that our `colorAccent` (button background) is `#FF4081`.

| Theme | Text Color | Contrast Ratio | WCAG2 Rating |
|-------|------------|----------------|--------------|
| Light | #DE000000 (87% black) | 5.69 | AA |
| Dark  | #FFFFFFFF (100% white) | 3.33 | A |