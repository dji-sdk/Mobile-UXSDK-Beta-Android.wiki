This widget shows the pre-flight status of the aircraft. The color of the background changes 
depending on the severity of the status. The widget background also blinks when the incoming message
is urgent. 

[[/images/widgets/preflightstatus/preFlightStatus.gif|PreFlightStatusWidget|width=357px|height=50px]]

This widget receives the pre-flight status as an object of the `WarningStatusItem` class which 
contains the message to be displayed, and the warning level and urgency of the message. The default colors
for the warning levels are as follows - 
* `WarningLevel.OFFLINE` -  Gray
* `WarningLevel.GOOD` -  Green
* `WarningLevel.WARNING` - Yellow
* `WarningLevel.ERROR` - Red
  
## Usage
```xml
<dji.ux.beta.widget.preflightstatus.PreFlightStatusWidget
    android:id="@+id/widget_preflight_status"
    android:layout_width="238dp"
    android:layout_height="33dp"/>
```
The ideal dimension ratio for this widget is `238:33`.

## Customizations
The UI elements can be customized to match the style of the user's application. The customizations
can be done using attributes in XML or programmatically using the APIs.

### XML Example
```xml
<dji.ux.beta.widget.preflightstatus.PreFlightStatusWidget
    android:id="@+id/widget_preflight_status"
    android:layout_width="357dp"
    android:layout_height="50dp"
    app:uxsdk_preFlightStatusMessageTextAppearance="@style/CustomTheme"
    app:uxsdk_preFlightStatusMessageTextSize="24sp"
    app:uxsdk_preFlightStatusMessageTextColor="@color/black"
    app:uxsdk_preFlightStatusBackgroundOfflineColor="@color/white"
    app:uxsdk_preFlightStatusBackgroundGoodColor="@color/blue"
    app:uxsdk_preFlightStatusBackgroundWarningColor="@color/orange"
    app:uxsdk_preFlightStatusBackgroundErrorColor="@color/pink"/>
```
[[/images/widgets/preflightstatus/customizedPreFlightStatus.gif|PreFlightStatusWidget|width=357px|height=50px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_preFlightStatusMessageTextAppearance` - The text appearance of the pre-flight status message text view.
* `uxsdk_preFlightStatusMessageTextSize` - The text size of the pre-flight status message text view.
* `uxsdk_preFlightStatusMessageTextColor` - The text color of the pre-flight status message text view.
* `uxsdk_preFlightStatusBackgroundErrorColor` - The background color of the pre-flight status background for `WarningLevel.ERROR`. The background will be a gradient from the input color to an alpha of zero.
* `uxsdk_preFlightStatusBackgroundWarningColor` - The background color of the pre-flight status background for `WarningLevel.WARNING`. The background will be a gradient from the input color to an alpha of zero.
* `uxsdk_preFlightStatusBackgroundGoodColor` - The background color of the pre-flight status background for `WarningLevel.GOOD`. The background will be a gradient from the input color to an alpha of zero.
* `uxsdk_preFlightStatusBackgroundOfflineColor` - The background color of the pre-flight status background for `WarningLevel.OFFLINE`. The background will be a gradient from the input color to an alpha of zero.
</details>

### Java Example
```java
PreFlightStatusWidget preFlightStatusWidget = findViewById(R.id.widget_preflight_status);
preFlightStatusWidget.setPreFlightStatusMessageTextAppearance(R.style.CustomTheme);
preFlightStatusWidget.setPreFlightStatusMessageTextSize(24f);
preFlightStatusWidget.setPreFlightStatusMessageTextColor(getResources().getColor(R.color.black));
preFlightStatusWidget.setPreFlightStatusBackgroundErrorColor(getResources().getColor(R.color.pink));
preFlightStatusWidget.setPreFlightStatusBackgroundWarningColor(getResources().getColor(R.color.orange));
preFlightStatusWidget.setPreFlightStatusBackgroundGoodColor(getResources().getColor(R.color.blue));
preFlightStatusWidget.setPreFlightStatusBackgroundOfflineColor(getResources().getColor(R.color.white));
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setPreFlightStatusMessageTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the pre-flight status message text view.
* `public void setPreFlightStatusMessageTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the pre-flight status message text view.
* `public void setPreFlightStatusMessageTextColor(@ColorInt int color)` - Set the text color for the pre-flight status message text view.
* `@Nullable public ColorStateList getPreFlightStatusMessageTextColors()` - Get current text color state list of the pre-flight status message text view.
* `@ColorInt public int getPreFlightStatusMessageTextColor()` - Get current text color of the pre-flight status message text view.
* `public void setPreFlightStatusMessageTextSize(@Dimension float textSize)` - Set the text size of the pre-flight status message text view.
* `@Dimension public float getPreFlightStatusMessageTextSize()` - Get current text size of the pre-flight status message text view.
* `public void setPreFlightStatusBackgroundErrorColor(@ColorInt int startColor)` - Set the background color of the pre-flight status error background. The background will be a gradient from the input color param to an alpha of zero.
* `public void setPreFlightStatusBackgroundErrorColors(@ColorInt int startColor, @ColorInt int endColor)` - Set the background colors of the pre-flight status error background. The background will be a gradient from the start color to the end color.
* `@RequiresApi(Build.VERSION_CODES.N) public int[] getPreFlightStatusBackgroundErrorColors()` - Get the background colors of the pre-flight status error background. Returns the colors used to draw the gradient, or null if the gradient is drawn using a single color or no colors.
* `public void setPreFlightStatusBackgroundWarningColor(@ColorInt int startColor)` - Set the background color of the pre-flight status warning background. The background will be a gradient from the input color param to an alpha of zero.
* `public void setPreFlightStatusBackgroundWarningColors(@ColorInt int startColor, @ColorInt int endColor)` - Set the background colors of the pre-flight status warning background. The background will be a gradient from the start color to the end color.
* `@RequiresApi(Build.VERSION_CODES.N) public int[] getPreFlightStatusBackgroundWarningColors()` - Get the background colors of the pre-flight status warning background. Returns the colors used to draw the gradient, or null if the gradient is drawn using a single color or no colors.
* `public void setPreFlightStatusBackgroundGoodColor(@ColorInt int startColor)` - Set the background color of the pre-flight status good background. The background will be a gradient from the input color param to an alpha of zero.
* `public void setPreFlightStatusBackgroundGoodColors(@ColorInt int startColor, @ColorInt int endColor)` - Set the background colors of the pre-flight status good background. The background will be a gradient from the start color to the end color.
* `@RequiresApi(Build.VERSION_CODES.N) public int[] getPreFlightStatusBackgroundGoodColors()` - Get the background colors of the pre-flight status good background. Returns the colors used to draw the gradient, or null if the gradient is drawn using a single color or no colors.
* `public void setPreFlightStatusBackgroundOfflineColor(@ColorInt int startColor)` - Set the background color of the pre-flight status offline background. The background will be a gradient from the input color param to an alpha of zero.
* `public void setPreFlightStatusBackgroundOfflineColors(@ColorInt int startColor, @ColorInt int endColor)` - Set the background colors of the pre-flight status offline background. The background will be a gradient from the start color to the end color.
* `@RequiresApi(Build.VERSION_CODES.N) public int[] getPreFlightStatusBackgroundOfflineColors()` - Get the background colors of the pre-flight status offline background. Returns the colors used to draw the gradient, or null if the gradient is drawn using a single color or no colors.
</details>