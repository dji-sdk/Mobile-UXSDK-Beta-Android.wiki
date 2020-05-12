The horizontal velocity widget shows the horizontal velocity of the aircraft. This uses the unit set in the global preferences
and the UNIT_TYPE UXKey and defaults to meters per second.

[[/images/widgets/horizontalvelocity/horizontalVelocity.gif|HorizontalVelocityWidget|width=372px|height=80px]]

## Usage
```xml
<dji.ux.beta.core.widget.horizontalvelocity.HorizontalVelocityWidget
    android:id="@+id/widget_horizontal_velocity"
    android:layout_width="284dp"
    android:layout_height="64dp"/>
```
The ideal dimension ratio for this widget is `81:16`.

## Customizations
The UI elements can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.core.widget.horizontalvelocity.HorizontalVelocityWidget
    android:id="@+id/widget_horizontal_velocity"
    android:layout_width="284dp"
    android:layout_height="64dp"
    android:background="@color/blue"
    app:uxsdk_speedMetricUnitType="kmPerHour"
    app:uxsdk_horizontalVelocityTitleTextAppearance="@style/CustomTheme"
    app:uxsdk_horizontalVelocityTitleBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_horizontalVelocityTitleTextColor="@color/black"
    app:uxsdk_horizontalVelocityTitleTextSize="40sp"
    app:uxsdk_horizontalVelocityValueTextAppearance="@style/CustomTheme"
    app:uxsdk_horizontalVelocityValueBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_horizontalVelocityValueTextColor="@color/black"
    app:uxsdk_horizontalVelocityValueTextSize="40sp"
    app:uxsdk_horizontalVelocityUnitTextAppearance="@style/CustomTheme"
    app:uxsdk_horizontalVelocityUnitBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_horizontalVelocityUnitTextColor="@color/black"
    app:uxsdk_horizontalVelocityUnitTextSize="40sp"/>
```
[[/images/widgets/horizontalvelocity/customizedHorizontalVelocityImperial.gif|HorizontalVelocityWidget|width=372px|height=80px]] [[/images/widgets/horizontalvelocity/customizedHorizontalVelocityMetricKmph.gif|HorizontalVelocityWidget|width=372px|height=80px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_speedMetricUnitType` - The type of metric unit (kilometers per hour or meters per second) that should be used for the horizontal velocity.
* `uxsdk_horizontalVelocityTitleTextAppearance` - The text appearance of the horizontal velocity title text view.
* `uxsdk_horizontalVelocityTitleTextSize` - The text size of the horizontal velocity title text view.
* `uxsdk_horizontalVelocityTitleTextColor` - The text color of the horizontal velocity title text view.
* `uxsdk_horizontalVelocityTitleBackgroundDrawable` - The drawable for the background of the horizontal velocity title text view.
* `uxsdk_horizontalVelocityValueTextAppearance` - The text appearance of the horizontal velocity value text view.
* `uxsdk_horizontalVelocityValueTextSize` - The text size of the horizontal velocity value text view.
* `uxsdk_horizontalVelocityValueTextColor` - The text color of the horizontal velocity value text view.
* `uxsdk_horizontalVelocityValueBackgroundDrawable` - The drawable for the background of the horizontal velocity value text view.
* `uxsdk_horizontalVelocityUnitTextAppearance` - The text appearance of the horizontal velocity unit text view.
* `uxsdk_horizontalVelocityUnitTextSize` - The text size of the horizontal velocity unit text view.
* `uxsdk_horizontalVelocityUnitTextColor` - The text color of the horizontal velocity unit text view.
* `uxsdk_horizontalVelocityUnitBackgroundDrawable` - The drawable for the background of the horizontal velocity unit text view.
</details>

### Java Example
```java
HorizontalVelocityWidget horizontalVelocityWidget = findViewById(R.id.widget_horizontal_velocity);
horizontalVelocityWidget.setHorizontalVelocityTitleTextAppearance(R.style.CustomTheme);
horizontalVelocityWidget.setHorizontalVelocityTitleTextColor(getResources().getColor(R.color.black));
horizontalVelocityWidget.setHorizontalVelocityTitleTextSize(40f);
horizontalVelocityWidget.setHorizontalVelocityTitleTextBackground(customBackgroundDrawable);
horizontalVelocityWidget.setHorizontalVelocityValueTextAppearance(R.style.CustomTheme);
horizontalVelocityWidget.setHorizontalVelocityValueTextColor(getResources().getColor(R.color.black));
horizontalVelocityWidget.setHorizontalVelocityValueTextSize(40f);
horizontalVelocityWidget.setHorizontalVelocityValueTextBackground(customBackgroundDrawable);
horizontalVelocityWidget.setHorizontalVelocityUnitTextAppearance(R.style.CustomTheme);
horizontalVelocityWidget.setHorizontalVelocityUnitTextColor(getResources().getColor(R.color.black));
horizontalVelocityWidget.setHorizontalVelocityUnitTextSize(40f);
horizontalVelocityWidget.setHorizontalVelocityUnitTextBackground(customBackgroundDrawable);
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setHorizontalVelocityTitleTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the horizontal velocity title text view.
* `public void setHorizontalVelocityTitleTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the horizontal velocity title text view.
* `public void setHorizontalVelocityTitleTextColor(@ColorInt int color)` - Set the text color for the horizontal velocity title text view.
* `public ColorStateList getHorizontalVelocityTitleTextColors()` - Get current text color state list of the horizontal velocity title text view.
* `public int getHorizontalVelocityTitleTextColor()` - Get current text color of the horizontal velocity title text view.
* `public void setHorizontalVelocityTitleTextSize(@Dimension float textSize)` - Set the text size of the horizontal velocity title text view.
* `public float getHorizontalVelocityTitleTextSize()` - Get current text size of the horizontal velocity title text view.
* `public void setHorizontalVelocityTitleTextBackground(@Nullable Drawable drawable)` - Set the background for the horizontal velocity title text view.
* `public void setHorizontalVelocityTitleTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the horizontal velocity title text view.
* `public Drawable getHorizontalVelocityTitleTextBackground()` - Get current background of the horizontal velocity title text view.
* `public void setHorizontalVelocityValueTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the horizontal velocity value text view.
* `public void setHorizontalVelocityValueTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the horizontal velocity value text view.
* `public void setHorizontalVelocityValueTextColor(@ColorInt int color)` - Set the text color for the horizontal velocity value text view.
* `public ColorStateList getHorizontalVelocityValueTextColors()` - Get current text color state list of the horizontal velocity value text view.
* `public int getHorizontalVelocityValueTextColor()` - Get current text color of the horizontal velocity value text view.
* `public void setHorizontalVelocityValueTextSize(@Dimension float textSize)` - Set the text size of the horizontal velocity value text view.
* `public float getHorizontalVelocityValueTextSize()` - Get current text size of the horizontal velocity value text view.
* `public void setHorizontalVelocityValueTextBackground(@Nullable Drawable drawable)` - Set the background for the horizontal velocity value text view.
* `public void setHorizontalVelocityValueTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the horizontal velocity value text view.
* `public Drawable getHorizontalVelocityValueTextBackground()` - Get current background of the horizontal velocity value text view.
* `public void setHorizontalVelocityUnitTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the horizontal velocity unit text view.
* `public void setHorizontalVelocityUnitTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the horizontal velocity  unit text view.
* `public void setHorizontalVelocityUnitTextColor(@ColorInt int color)` - Set the text color for the horizontal velocity unit text view.
* `public ColorStateList getHorizontalVelocityUnitTextColors()` - Get current text color state list of the horizontal velocity unit text view.
* `public int getHorizontalVelocityUnitTextColor()` - Get current text color of the horizontal velocity unit text view.
* `public void setHorizontalVelocityUnitTextSize(@Dimension float textSize)` - Set the text size of the horizontal velocity unit text view.
* `public float getHorizontalVelocityUnitTextSize()` - Get current text size of the horizontal velocity unit text view.
* `public void setHorizontalVelocityUnitTextBackground(@Nullable Drawable drawable)` - Set the background for the horizontal velocity unit text view.
* `public void setHorizontalVelocityUnitTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the horizontal velocity unit text view.
* `public Drawable getHorizontalVelocityUnitTextBackground()` - Get current background of the horizontal velocity unit text view.

</details>