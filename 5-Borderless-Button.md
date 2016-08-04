Borderless buttons are a great way to display buttons inline with content with little distraction. It does not elevate and only fills with background color when pressed.

Forgot Password UI is usually just a simple text with least emphasis on screen. One way of doing it is using a `TextView` and set a click listener. `TextView` does not have touch feedback by default. You could use the `?selectableItemBackground` trick you learned in 3-Icon-Tint. It would work but it gives you a very boxy or sharp edges rectangle and have to add paddings to make it look nicer.

```xml
<TextView
    android:id="@+id/forgot_pw"
    ...
    android:text="Forgot Password?" />
```

There is a better way, change your `TextView` to a `Button` and apply the Borderless Button style. It gives a nice rounded edge rectangle and gives you paddings.
```xml
<Button
    android:id="@+id/forgot_pw"
    style="@style/Widget.AppCompat.Button.Borderless"
    ...
    android:text="Forgot Password?" />
```

The result

![Borderless button](https://raw.githubusercontent.com/andhie/ZooperkoolApp/master/screenshot/borderless.png)