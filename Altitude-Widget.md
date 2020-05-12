The altitude widget shows the current altitude of the aircraft. This uses the unit set in the global preferences
and the UNIT_TYPE UXKey and defaults to meters.

[[/images/widgets/altitude/altitude.gif|AltitudeWidget|width=372px|height=80px]]

## Usage
```xml
<dji.ux.beta.core.widget.altitude.AltitudeWidget
    android:id="@+id/widget_altitude"
    android:layout_width="284dp"
    android:layout_height="64dp"/>
```
The ideal dimension ratio for this widget is `81:16`.

## Customizations
The UI elements can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.core.widget.altitude.AltitudeWidget
    android:id="@+id/widget_altitude"
    android:layout_width="284dp"
    android:layout_height="64dp"
    android:background="@color/blue"
    app:uxsdk_altitudeTitleTextAppearance="@style/CustomTheme"
    app:uxsdk_altitudeTitleBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_altitudeTitleTextColor="@color/black"
    app:uxsdk_altitudeTitleTextSize="40sp"
    app:uxsdk_altitudeValueTextAppearance="@style/CustomTheme"
    app:uxsdk_altitudeValueBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_altitudeValueTextColor="@color/black"
    app:uxsdk_altitudeValueTextSize="40sp"
    app:uxsdk_altitudeUnitTextAppearance="@style/CustomTheme"
    app:uxsdk_altitudeUnitBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_altitudeUnitTextColor="@color/black"
    app:uxsdk_altitudeUnitTextSize="40sp"/>
```
[[/images/widgets/altitude/customizedAltitude.gif|AltitudeWidget|width=372px|height=80px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_altitudeTitleTextAppearance` - The text appearance of the altitude title text view.
* `uxsdk_altitudeTitleTextSize` - The text size of the altitude title text view.
* `uxsdk_altitudeTitleTextColor` - The text color of the altitude title text view.
* `uxsdk_altitudeTitleBackgroundDrawable` - The drawable for the background of the altitude title text view.
* `uxsdk_altitudeValueTextAppearance` - The text appearance of the altitude value text view.
* `uxsdk_altitudeValueTextSize` - The text size of the altitude value text view.
* `uxsdk_altitudeValueTextColor` - The text color of the altitude value text view.
* `uxsdk_altitudeValueBackgroundDrawable` - The drawable for the background of the altitude value text view.
* `uxsdk_altitudeUnitTextAppearance` - The text appearance of the altitude unit text view.
* `uxsdk_altitudeUnitTextSize` - The text size of the altitude unit text view.
* `uxsdk_altitudeUnitTextColor` - The text color of the altitude unit text view.
* `uxsdk_altitudeUnitBackgroundDrawable` - The drawable for the background of the altitude unit text view.
</details>

### Java Example
```java
AltitudeWidget altitudeWidget = findViewById(R.id.widget_altitude);
altitudeWidget.setAltitudeTitleTextAppearance(R.style.CustomTheme);
altitudeWidget.setAltitudeTitleTextColor(getResources().getColor(R.color.black));
altitudeWidget.setAltitudeTitleTextSize(40f);
altitudeWidget.setAltitudeTitleTextBackground(customBackgroundDrawable);
altitudeWidget.setAltitudeValueTextAppearance(R.style.CustomTheme);
altitudeWidget.setAltitudeValueTextColor(getResources().getColor(R.color.black));
altitudeWidget.setAltitudeValueTextSize(40f);
altitudeWidget.setAltitudeValueTextBackground(customBackgroundDrawable);
altitudeWidget.setAltitudeUnitTextAppearance(R.style.CustomTheme);
altitudeWidget.setAltitudeUnitTextColor(getResources().getColor(R.color.black));
altitudeWidget.setAltitudeUnitTextSize(40f);
altitudeWidget.setAltitudeUnitTextBackground(customBackgroundDrawable);
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setAltitudeTitleTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the altitude title text view.
* `public void setAltitudeTitleTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the altitude title text view.
* `public void setAltitudeTitleTextColor(@ColorInt int color)` - Set the text color for the altitude title text view.
* `public ColorStateList getAltitudeTitleTextColors()` - Get current text color state list of the altitude title text view.
* `public int getAltitudeTitleTextColor()` - Get current text color of the altitude title text view.
* `public void setAltitudeTitleTextSize(@Dimension float textSize)` - Set the text size of the altitude title text view.
* `public float getAltitudeTitleTextSize()` - Get current text size of the altitude title text view.
* `public void setAltitudeTitleTextBackground(@Nullable Drawable drawable)` - Set the background for the altitude title text view.
* `public void setAltitudeTitleTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the altitude title text view.
* `public Drawable getAltitudeTitleTextBackground()` - Get current background of the altitude title text view.
* `public void setAltitudeValueTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the altitude value text view.
* `public void setAltitudeValueTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the altitude value text view.
* `public void setAltitudeValueTextColor(@ColorInt int color)` - Set the text color for the altitude value text view.
* `public ColorStateList getAltitudeValueTextColors()` - Get current text color state list of the altitude value text view.
* `public int getAltitudeValueTextColor()` - Get current text color of the altitude value text view.
* `public void setAltitudeValueTextSize(@Dimension float textSize)` - Set the text size of the altitude value text view.
* `public float getAltitudeValueTextSize()` - Get current text size of the altitude value text view.
* `public void setAltitudeValueTextBackground(@Nullable Drawable drawable)` - Set the background for the altitude value text view.
* `public void setAltitudeValueTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the altitude value text view.
* `public Drawable getAltitudeValueTextBackground()` - Get current background of the altitude value text view.
* `public void setAltitudeUnitTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the altitude unit text view.
* `public void setAltitudeUnitTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the altitude unit text view.
* `public void setAltitudeUnitTextColor(@ColorInt int color)` - Set the text color for the altitude unit text view.
* `public ColorStateList getAltitudeUnitTextColors()` - Get current text color state list of the altitude unit text view.
* `public int getAltitudeUnitTextColor()` - Get current text color of the altitude unit text view.
* `public void setAltitudeUnitTextSize(@Dimension float textSize)` - Set the text size of the altitude unit text view.
* `public float getAltitudeUnitTextSize()` - Get current text size of the altitude unit text view.
* `public void setAltitudeUnitTextBackground(@Nullable Drawable drawable)` - Set the background for the altitude unit text view.
* `public void setAltitudeUnitTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the altitude unit text view.
* `public Drawable getAltitudeUnitTextBackground()` - Get current background of the altitude unit text view.
</details>