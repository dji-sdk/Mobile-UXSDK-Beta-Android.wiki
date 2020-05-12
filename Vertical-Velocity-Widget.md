The vertical velocity widget shows the vertical velocity of the aircraft. This uses the unit set in the global preferences
and the UNIT_TYPE UXKey and defaults to meters per second.

[[/images/widgets/verticalvelocity/verticalVelocity.gif|VerticalVelocityWidget|width=372px|height=80px]]

## Usage
```xml
<dji.ux.beta.core.widget.verticalvelocity.VerticalVelocityWidget
    android:id="@+id/widget_vertical_velocity"
    android:layout_width="284dp"
    android:layout_height="64dp"/>
```
The ideal dimension ratio for this widget is `81:16`.

## Customizations
The UI elements can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.core.widget.verticalvelocity.VerticalVelocityWidget
    android:id="@+id/widget_vertical_velocity"
    android:layout_width="284dp"
    android:layout_height="64dp"
    android:background="@color/blue"
    app:uxsdk_verticalVelocityTitleTextAppearance="@style/CustomTheme"
    app:uxsdk_verticalVelocityTitleBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_verticalVelocityTitleTextColor="@color/black"
    app:uxsdk_verticalVelocityTitleTextSize="40sp"
    app:uxsdk_verticalVelocityValueTextAppearance="@style/CustomTheme"
    app:uxsdk_verticalVelocityValueBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_verticalVelocityValueTextColor="@color/black"
    app:uxsdk_verticalVelocityValueTextSize="40sp"
    app:uxsdk_verticalVelocityUnitTextAppearance="@style/CustomTheme"
    app:uxsdk_verticalVelocityUnitBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_verticalVelocityUnitTextColor="@color/black"
    app:uxsdk_verticalVelocityUnitTextSize="40sp"
    app:uxsdk_upwardVerticalVelocityIcon="@drawable/ic_custom_arrow_upward"
    app:uxsdk_downwardVerticalVelocityIcon="@drawable/ic_custom_arrow_downward"/>
```
[[/images/widgets/verticalvelocity/customizedVerticalVelocity.gif|VerticalVelocityWidget|width=372px|height=80px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_verticalVelocityTitleTextAppearance` - The text appearance of the vertical velocity title text view.
* `uxsdk_verticalVelocityTitleTextSize` - The text size of the vertical velocity title text view.
* `uxsdk_verticalVelocityTitleTextColor` - The text color of the vertical velocity title text view.
* `uxsdk_verticalVelocityTitleBackgroundDrawable` - The drawable for the background of the vertical velocity title text view.
* `uxsdk_verticalVelocityValueTextAppearance` - The text appearance of the vertical velocity value text view.
* `uxsdk_verticalVelocityValueTextSize` - The text size of the vertical velocity value text view.
* `uxsdk_verticalVelocityValueTextColor` - The text color of the vertical velocity value text view.
* `uxsdk_verticalVelocityValueBackgroundDrawable` - The drawable for the background of the vertical velocity value text view.
* `uxsdk_verticalVelocityUnitTextAppearance` - The text appearance of the vertical velocity unit text view.
* `uxsdk_verticalVelocityUnitTextSize` - The text size of the vertical velocity unit text view.
* `uxsdk_verticalVelocityUnitTextColor` - The text color of the vertical velocity unit text view.
* `uxsdk_verticalVelocityUnitBackgroundDrawable` - The drawable for the background of the vertical velocity unit text view.
* `uxsdk_upwardVerticalVelocityIcon` - The drawable for the upward vertical velocity icon.
* `uxsdk_downwardVerticalVelocityIcon` - The drawable for the downward vertical velocity icon.
</details>

### Java Example
```java
VerticalVelocityWidget verticalVelocityWidget = findViewById(R.id.widget_vertical_velocity);
verticalVelocityWidget.setVerticalVelocityTitleTextAppearance(R.style.CustomTheme);
verticalVelocityWidget.setVerticalVelocityTitleTextColor(getResources().getColor(R.color.black));
verticalVelocityWidget.setVerticalVelocityTitleTextSize(40f);
verticalVelocityWidget.setVerticalVelocityTitleTextBackground(customBackgroundDrawable);
verticalVelocityWidget.setVerticalVelocityValueTextAppearance(R.style.CustomTheme);
verticalVelocityWidget.setVerticalVelocityValueTextColor(getResources().getColor(R.color.black));
verticalVelocityWidget.setVerticalVelocityValueTextSize(40f);
verticalVelocityWidget.setVerticalVelocityValueTextBackground(customBackgroundDrawable);
verticalVelocityWidget.setVerticalVelocityUnitTextAppearance(R.style.CustomTheme);
verticalVelocityWidget.setVerticalVelocityUnitTextColor(getResources().getColor(R.color.black));
verticalVelocityWidget.setVerticalVelocityUnitTextSize(40f);
verticalVelocityWidget.setVerticalVelocityUnitTextBackground(customBackgroundDrawable);
verticalVelocityWidget.setUpwardVerticalVelocityIcon(R.drawable.custom_upward_drawable);
verticalVelocityWidget.setDownwardVerticalVelocityIcon(customDownwardVelocityIcon);
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setVerticalVelocityTitleTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the vertical velocity title text view.
* `public void setVerticalVelocityTitleTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the vertical velocity title text view.
* `public void setVerticalVelocityTitleTextColor(@ColorInt int color)` - Set the text color for the vertical velocity title text view.
* `public ColorStateList getVerticalVelocityTitleTextColors()` - Get current text color state list of the vertical velocity title text view.
* `public int getVerticalVelocityTitleTextColor()` - Get current text color of the vertical velocity title text view.
* `public void setVerticalVelocityTitleTextSize(@Dimension float textSize)` - Set the text size of the vertical velocity title text view.
* `public float getVerticalVelocityTitleTextSize()` - Get current text size of the vertical velocity title text view.
* `public void setVerticalVelocityTitleTextBackground(@Nullable Drawable drawable)` - Set the background for the vertical velocity title text view.
* `public void setVerticalVelocityTitleTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the vertical velocity title text view.
* `public Drawable getVerticalVelocityTitleTextBackground()` - Get current background of the vertical velocity title text view.
* `public void setUpwardVerticalVelocityIcon(@DrawableRes int resourceId)` - Set the resource ID for the upward vertical velocity icon.
* `public void setUpwardVerticalVelocityIcon(@Nullable Drawable icon)` - Set the drawable resource for the upward vertical velocity icon.
* `public void setDownwardVerticalVelocityIcon(@DrawableRes int resourceId)` - Set the resource ID for the downward vertical velocity icon.
* `public void setDownwardVerticalVelocityIcon(@Nullable Drawable icon)` - Set the drawable resource for the downward vertical velocity icon.
* `public Drawable getUpwardVerticalVelocityIcon()` - Get the drawable resource for the upward vertical velocity icon.
* `public Drawable getDownwardVerticalVelocityIcon()` - Get the drawable resource for the downward vertical velocity icon.
* `public void setVerticalVelocityIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the vertical velocity icon's background.
* `public void setVerticalVelocityIconBackground(@Nullable Drawable background)` - Set the drawable resource for the vertical velocity icon's background.
* `public Drawable getVerticalVelocityIconBackground()` - Get the background drawable resource for the vertical velocity icon.
* `public void setVerticalVelocityValueTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the vertical velocity value text view.
* `public void setVerticalVelocityValueTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the vertical velocity value text view.
* `public void setVerticalVelocityValueTextColor(@ColorInt int color)` - Set the text color for the vertical velocity value text view.
* `public ColorStateList getVerticalVelocityValueTextColors()` - Get current text color state list of the vertical velocity value text view.
* `public int getVerticalVelocityValueTextColor()` - Get current text color of the vertical velocity value text view.
* `public void setVerticalVelocityValueTextSize(@Dimension float textSize)` - Set the text size of the vertical velocity value text view.
* `public float getVerticalVelocityValueTextSize()` - Get current text size of the vertical velocity value text view.
* `public void setVerticalVelocityValueTextBackground(@Nullable Drawable drawable)` - Set the background for the vertical velocity value text view.
* `public void setVerticalVelocityValueTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the vertical velocity value text view.
* `public Drawable getVerticalVelocityValueTextBackground()` - Get current background of the vertical velocity value text view.
* `public void setVerticalVelocityUnitTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the vertical velocity unit text view.
* `public void setVerticalVelocityUnitTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the vertical velocity  unit text view.
* `public void setVerticalVelocityUnitTextColor(@ColorInt int color)` - Set the text color for the vertical velocity unit text view.
* `public ColorStateList getVerticalVelocityUnitTextColors()` - Get current text color state list of the vertical velocity unit text view.
* `public int getVerticalVelocityUnitTextColor()` - Get current text color of the vertical velocity unit text view.
* `public void setVerticalVelocityUnitTextSize(@Dimension float textSize)` - Set the text size of the vertical velocity unit text view.
* `public float getVerticalVelocityUnitTextSize()` - Get current text size of the vertical velocity unit text view.
* `public void setVerticalVelocityUnitTextBackground(@Nullable Drawable drawable)` - Set the background for the vertical velocity unit text view.
* `public void setVerticalVelocityUnitTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the vertical velocity unit text view.
* `public Drawable getVerticalVelocityUnitTextBackground()` - Get current background of the vertical velocity unit text view.
</details>