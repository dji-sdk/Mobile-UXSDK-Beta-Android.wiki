The distance RC widget shows the distance between the current location of the aircraft and the location of the RC (pilot). 
This widget uses the unit set in the global preferences and the UNIT_TYPE UXKey and defaults to meters.

Note: You must have the Remote Controller GPS module connected to the remote controller for this widget to be active.

[[/images/widgets/distancerc/distanceRC.gif|DistanceRCWidget|width=372px|height=80px]]

## Usage
```xml
<dji.ux.beta.widget.distancerc.DistanceRCWidget
    android:id="@+id/widget_distance_rc"
    android:layout_width="284dp"
    android:layout_height="64dp"/>
```
The ideal dimension ratio for this widget is `81:16`.

## Customizations
The UI elements can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.widget.distancerc.DistanceRCWidget
    android:id="@+id/widget_distance_rc"
    android:layout_width="284dp"
    android:layout_height="64dp"
    android:background="@color/blue"
    app:uxsdk_distanceRCTitleTextAppearance="@style/CustomTheme"
    app:uxsdk_distanceRCTitleBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_distanceRCTitleTextColor="@color/black"
    app:uxsdk_distanceRCTitleTextSize="40sp"
    app:uxsdk_distanceRCValueTextAppearance="@style/CustomTheme"
    app:uxsdk_distanceRCValueBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_distanceRCValueTextColor="@color/black"
    app:uxsdk_distanceRCValueTextSize="40sp"
    app:uxsdk_distanceRCUnitTextAppearance="@style/CustomTheme"
    app:uxsdk_distanceRCUnitBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_distanceRCUnitTextColor="@color/black"
    app:uxsdk_distanceRCUnitTextSize="40sp"/>
```
[[/images/widgets/distancerc/customizedDistanceRC.gif|DistanceRCWidget|width=372px|height=80px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_distanceRCTitleTextAppearance` - The text appearance of the distance from RC title text view.
* `uxsdk_distanceRCTitleTextSize` - The text size of the distance from RC title text view.
* `uxsdk_distanceRCTitleTextColor` - The text color of the distance from RC title text view.
* `uxsdk_distanceRCTitleBackgroundDrawable` - The drawable for the background of the distance from RC title text view.
* `uxsdk_distanceRCValueTextAppearance` - The text appearance of the distance from RC value text view.
* `uxsdk_distanceRCValueTextSize` - The text size of the distance from RC value text view.
* `uxsdk_distanceRCValueTextColor` - The text color of the distance from RC value text view.
* `uxsdk_distanceRCValueBackgroundDrawable` - The drawable for the background of the distance from RC value text view.
* `uxsdk_distanceRCUnitTextAppearance` - The text appearance of the distance from RC unit text view.
* `uxsdk_distanceRCUnitTextSize` - The text size of the distance from RC unit text view.
* `uxsdk_distanceRCUnitTextColor` - The text color of the distance from RC unit text view.
* `uxsdk_distanceRCUnitBackgroundDrawable` - The drawable for the background of the distance from RC unit text view.
</details>

### Java Example
```java
DistanceRCWidget distanceRCWidget = findViewById(R.id.widget_distance_rc);
distanceRCWidget.setDistanceRCTitleTextAppearance(R.style.CustomTheme);
distanceRCWidget.setDistanceRCTitleTextColor(getResources().getColor(R.color.black));
distanceRCWidget.setDistanceRCTitleTextSize(40f);
distanceRCWidget.setDistanceRCTitleTextBackground(customBackgroundDrawable);
distanceRCWidget.setDistanceRCValueTextAppearance(R.style.CustomTheme);
distanceRCWidget.setDistanceRCValueTextColor(getResources().getColor(R.color.black));
distanceRCWidget.setDistanceRCValueTextSize(40f);
distanceRCWidget.setDistanceRCValueTextBackground(customBackgroundDrawable);
distanceRCWidget.setDistanceRCUnitTextAppearance(R.style.CustomTheme);
distanceRCWidget.setDistanceRCUnitTextColor(getResources().getColor(R.color.black));
distanceRCWidget.setDistanceRCUnitTextSize(40f);
distanceRCWidget.setDistanceRCUnitTextBackground(customBackgroundDrawable);
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setDistanceRCTitleTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the distance from RC title text view.
* `public void setDistanceRCTitleTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the distance from RC title text view.
* `public void setDistanceRCTitleTextColor(@ColorInt int color)` - Set the text color for the distance from RC title text view.
* `public ColorStateList getDistanceRCTitleTextColors()` - Get current text color state list of the distance from RC title text view.
* `public int getDistanceRCTitleTextColor()` - Get current text color of the distance from RC title text view.
* `public void setDistanceRCTitleTextSize(@Dimension float textSize)` - Set the text size of the distance from RC title text view.
* `public float getDistanceRCTitleTextSize()` - Get current text size of the distance from RC title text view.
* `public void setDistanceRCTitleTextBackground(@Nullable Drawable drawable)` - Set the background for the distance from RC title text view.
* `public void setDistanceRCTitleTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the distance from RC title text view.
* `public Drawable getDistanceRCTitleTextBackground()` - Get current background of the distance from RC title text view.
* `public void setDistanceRCValueTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the distance from RC value text view.
* `public void setDistanceRCValueTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the distance from RC value text view.
* `public void setDistanceRCValueTextColor(@ColorInt int color)` - Set the text color for the distance from RC value text view.
* `public ColorStateList getDistanceRCValueTextColors()` - Get current text color state list of the distance from RC value text view.
* `public int getDistanceRCValueTextColor()` - Get current text color of the distance from RC value text view.
* `public void setDistanceRCValueTextSize(@Dimension float textSize)` - Set the text size of the distance from RC value text view.
* `public float getDistanceRCValueTextSize()` - Get current text size of the distance from RC value text view.
* `public void setDistanceRCValueTextBackground(@Nullable Drawable drawable)` - Set the background for the distance from RC value text view.
* `public void setDistanceRCValueTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the distance from RC value text view.
* `public Drawable getDistanceRCValueTextBackground()` - Get current background of the distance from RC value text view.
* `public void setDistanceRCUnitTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the distance from RC unit text view.
* `public void setDistanceRCUnitTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the distance from RC  unit text view.
* `public void setDistanceRCUnitTextColor(@ColorInt int color)` - Set the text color for the distance from RC unit text view.
* `public ColorStateList getDistanceRCUnitTextColors()` - Get current text color state list of the distance from RC unit text view.
* `public int getDistanceRCUnitTextColor()` - Get current text color of the distance from RC unit text view.
* `public void setDistanceRCUnitTextSize(@Dimension float textSize)` - Set the text size of the distance from RC unit text view.
* `public float getDistanceRCUnitTextSize()` - Get current text size of the distance from RC unit text view.
* `public void setDistanceRCUnitTextBackground(@Nullable Drawable drawable)` - Set the background for the distance from RC unit text view.
* `public void setDistanceRCUnitTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the distance from RC unit text view.
* `public Drawable getDistanceRCUnitTextBackground()` - Get current background of the distance from RC unit text view.

</details>