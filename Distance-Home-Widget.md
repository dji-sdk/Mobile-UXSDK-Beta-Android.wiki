The distance home widget shows the distance between the current location of the aircraft and its home location. 
This widget uses the unit set in the global preferences and the UNIT_TYPE UXKey and defaults to meters.

[[/images/widgets/distancehome/distanceHome.gif|DistanceHomeWidget|width=372px|height=80px]]

## Usage
```xml
<dji.ux.beta.core.widget.distancehome.DistanceHomeWidget
    android:id="@+id/widget_distance_home"
    android:layout_width="284dp"
    android:layout_height="64dp"/>
```
The ideal dimension ratio for this widget is `81:16`.

## Customizations
The UI elements can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.core.widget.distancehome.DistanceHomeWidget
    android:id="@+id/widget_distance_home"
    android:layout_width="284dp"
    android:layout_height="64dp"
    android:background="@color/blue"
    app:uxsdk_distanceHomeTitleTextAppearance="@style/CustomTheme"
    app:uxsdk_distanceHomeTitleBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_distanceHomeTitleTextColor="@color/black"
    app:uxsdk_distanceHomeTitleTextSize="40sp"
    app:uxsdk_distanceHomeValueTextAppearance="@style/CustomTheme"
    app:uxsdk_distanceHomeValueBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_distanceHomeValueTextColor="@color/black"
    app:uxsdk_distanceHomeValueTextSize="40sp"
    app:uxsdk_distanceHomeUnitTextAppearance="@style/CustomTheme"
    app:uxsdk_distanceHomeUnitBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_distanceHomeUnitTextColor="@color/black"
    app:uxsdk_distanceHomeUnitTextSize="40sp"/>
```
[[/images/widgets/distancehome/customizedDistanceHome.gif|DistanceHomeWidget|width=372px|height=80px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_distanceHomeTitleTextAppearance` - The text appearance of the distance from home title text view.
* `uxsdk_distanceHomeTitleTextSize` - The text size of the distance from home title text view.
* `uxsdk_distanceHomeTitleTextColor` - The text color of the distance from home title text view.
* `uxsdk_distanceHomeTitleBackgroundDrawable` - The drawable for the background of the distance from home title text view.
* `uxsdk_distanceHomeValueTextAppearance` - The text appearance of the distance from home value text view.
* `uxsdk_distanceHomeValueTextSize` - The text size of the distance from home value text view.
* `uxsdk_distanceHomeValueTextColor` - The text color of the distance from home value text view.
* `uxsdk_distanceHomeValueBackgroundDrawable` - The drawable for the background of the distance from home value text view.
* `uxsdk_distanceHomeUnitTextAppearance` - The text appearance of the distance from home unit text view.
* `uxsdk_distanceHomeUnitTextSize` - The text size of the distance from home unit text view.
* `uxsdk_distanceHomeUnitTextColor` - The text color of the distance from home unit text view.
* `uxsdk_distanceHomeUnitBackgroundDrawable` - The drawable for the background of the distance from home unit text view.
</details>

### Java Example
```java
DistanceHomeWidget distanceHomeWidget = findViewById(R.id.widget_distance_home);
distanceHomeWidget.setDistanceHomeTitleTextAppearance(R.style.CustomTheme);
distanceHomeWidget.setDistanceHomeTitleTextColor(getResources().getColor(R.color.black));
distanceHomeWidget.setDistanceHomeTitleTextSize(40f);
distanceHomeWidget.setDistanceHomeTitleTextBackground(customBackgroundDrawable);
distanceHomeWidget.setDistanceHomeValueTextAppearance(R.style.CustomTheme);
distanceHomeWidget.setDistanceHomeValueTextColor(getResources().getColor(R.color.black));
distanceHomeWidget.setDistanceHomeValueTextSize(40f);
distanceHomeWidget.setDistanceHomeValueTextBackground(customBackgroundDrawable);
distanceHomeWidget.setDistanceHomeUnitTextAppearance(R.style.CustomTheme);
distanceHomeWidget.setDistanceHomeUnitTextColor(getResources().getColor(R.color.black));
distanceHomeWidget.setDistanceHomeUnitTextSize(40f);
distanceHomeWidget.setDistanceHomeUnitTextBackground(customBackgroundDrawable);
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setDistanceHomeTitleTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the distance from home title text view.
* `public void setDistanceHomeTitleTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the distance from home title text view.
* `public void setDistanceHomeTitleTextColor(@ColorInt int color)` - Set the text color for the distance from home title text view.
* `public ColorStateList getDistanceHomeTitleTextColors()` - Get current text color state list of the distance from home title text view.
* `public int getDistanceHomeTitleTextColor()` - Get current text color of the distance from home title text view.
* `public void setDistanceHomeTitleTextSize(@Dimension float textSize)` - Set the text size of the distance from home title text view.
* `public float getDistanceHomeTitleTextSize()` - Get current text size of the distance from home title text view.
* `public void setDistanceHomeTitleTextBackground(@Nullable Drawable drawable)` - Set the background for the distance from home title text view.
* `public void setDistanceHomeTitleTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the distance from home title text view.
* `public Drawable getDistanceHomeTitleTextBackground()` - Get current background of the distance from home title text view.
* `public void setDistanceHomeValueTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the distance from home value text view.
* `public void setDistanceHomeValueTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the distance from home value text view.
* `public void setDistanceHomeValueTextColor(@ColorInt int color)` - Set the text color for the distance from home value text view.
* `public ColorStateList getDistanceHomeValueTextColors()` - Get current text color state list of the distance from home value text view.
* `public int getDistanceHomeValueTextColor()` - Get current text color of the distance from home value text view.
* `public void setDistanceHomeValueTextSize(@Dimension float textSize)` - Set the text size of the distance from home value text view.
* `public float getDistanceHomeValueTextSize()` - Get current text size of the distance from home value text view.
* `public void setDistanceHomeValueTextBackground(@Nullable Drawable drawable)` - Set the background for the distance from home value text view.
* `public void setDistanceHomeValueTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the distance from home value text view.
* `public Drawable getDistanceHomeValueTextBackground()` - Get current background of the distance from home value text view.
* `public void setDistanceHomeUnitTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the distance from home unit text view.
* `public void setDistanceHomeUnitTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the distance from home unit text view.
* `public void setDistanceHomeUnitTextColor(@ColorInt int color)` - Set the text color for the distance from home unit text view.
* `public ColorStateList getDistanceHomeUnitTextColors()` - Get current text color state list of the distance from home unit text view.
* `public int getDistanceHomeUnitTextColor()` - Get current text color of the distance from home unit text view.
* `public void setDistanceHomeUnitTextSize(@Dimension float textSize)` - Set the text size of the distance from home unit text view.
* `public float getDistanceHomeUnitTextSize()` - Get current text size of the distance from home unit text view.
* `public void setDistanceHomeUnitTextBackground(@Nullable Drawable drawable)` - Set the background for the distance from home unit text view.
* `public void setDistanceHomeUnitTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the distance from home unit text view.
* `public Drawable getDistanceHomeUnitTextBackground()` - Get current background of the distance from home unit text view.
</details>