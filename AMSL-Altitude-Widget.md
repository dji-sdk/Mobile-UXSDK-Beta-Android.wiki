The AMSL altitude widget shows the current above-mean-sea-level(AMSL) altitude, which is the altitude of the aircraft against the average sea level. This widget uses the unit set in the global preferences and the UNIT_TYPE UXKey and defaults to meters. The default title is set to "AMSL".

[[/images/widgets/amslaltitude/AMSLOriginal.gif|AltitudeWidget|width=372px|height=80px]]

## Usage
```xml
<dji.ux.beta.core.widget.amslaltitude.AMSLAltitudeWidget
    android:id="@+id/widget_amsl_altitude"
    android:layout_width="284dp"
    android:layout_height="64dp"/>
```
The ideal dimension ratio for this widget is `81:16`.

## Customizations
The UI elements can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.core.widget.amslaltitude.AMSLAltitudeWidget
    android:id="@+id/widget_amsl_altitude"
    android:layout_width="284dp"
    android:layout_height="64dp"
    android:background="@color/blue"
    app:uxsdk_amslAltitudeTitleText="@string/uxsdk_amsl_altitude_title"
    app:uxsdk_amslAltitudeTitleTextAppearance="@style/CustomTheme"
    app:uxsdk_amslAltitudeTitleBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_amslAltitudeTitleTextColor="@color/black"
    app:uxsdk_amslAltitudeTitleTextSize="30sp"
    app:uxsdk_amslAltitudeValueTextAppearance="@style/CustomTheme"
    app:uxsdk_amslAltitudeValueBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_amslAltitudeValueTextColor="@color/black"
    app:uxsdk_amslAltitudeValueTextSize="30sp"
    app:uxsdk_amslAltitudeUnitTextAppearance="@style/CustomTheme"
    app:uxsdk_amslAltitudeUnitBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_amslAltitudeUnitTextColor="@color/black"
    app:uxsdk_amslAltitudeUnitTextSize="30sp"/>
```
[[/images/widgets/amslaltitude/AMSLCustomize.gif|AltitudeWidget|width=372px|height=80px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_amslAltitudeTitleText` - The text of the AMSL altitude title text view.
* `uxsdk_amslAltitudeTitleTextAppearance` - The text appearance of the AMSL altitude title text view.
* `uxsdk_amslAltitudeTitleTextSize` - The text size of the AMSL altitude title text view.
* `uxsdk_amslAltitudeTitleTextColor` - The text color of the AMSL altitude title text view.
* `uxsdk_amslAltitudeTitleBackgroundDrawable` - The drawable for the background of the AMSL altitude title text view.
* `uxsdk_amslAltitudeValueTextAppearance` - The text appearance of the AMSL altitude value text view.
* `uxsdk_amslAltitudeValueTextSize` - The text size of the AMSL altitude value text view.
* `uxsdk_amslAltitudeValueTextColor` - The text color of the AMSL altitude value text view.
* `uxsdk_amslAltitudeValueBackgroundDrawable` - The drawable for the background of the AMSL altitude value text view.
* `uxsdk_amslAltitudeUnitTextAppearance` - The text appearance of the AMSL altitude unit text view.
* `uxsdk_amslAltitudeUnitTextSize` - The text size of the AMSL altitude unit text view.
* `uxsdk_amslAltitudeUnitTextColor` - The text color of the AMSL altitude unit text view.
* `uxsdk_amslAltitudeUnitBackgroundDrawable` - The drawable for the background of the AMAL altitude unit text view.
</details>

### Java Example
```java
AMSLAltitudeWidget amslAltitudeWidget = findViewById(R.id.widget_amsl_altitude);
amslAltitudeWidget.setAMSLAltitudeTitleText(getResources().getString(R.string.uxsdk_amsl_altitude_title));
amslAltitudeWidget.setAMSLAltitudeTitleTextAppearance(R.style.CustomTheme);
amslAltitudeWidget.setAMSLAltitudeTitleTextColor(getResources().getColor(R.color.black));
amslAltitudeWidget.setAMSLAltitudeTitleTextSize(getResources().getDimension(R.dimen.uxsdk_amsl_altitude_title_text_size));
amslAltitudeWidget.setAMSLAltitudeTitleTextBackground(customBackgroundDrawable);
amslAltitudeWidget.setAMSLAltitudeValueTextAppearance(R.style.CustomTheme);
amslAltitudeWidget.setAMSLAltitudeValueTextColor(getResources().getColor(R.color.black));
amslAltitudeWidget.setAMSLAltitudeValueTextSize(getResources().getDimension(R.dimen.uxsdk_amsl_altitude_value_text_size));
amslAltitudeWidget.setAMSLAltitudeValueTextBackground(customBackgroundDrawable);
amslAltitudeWidget.setAMSLAltitudeUnitTextAppearance(R.style.CustomTheme);
amslAltitudeWidget.setAMSLAltitudeUnitTextColor(getResources().getColor(R.color.black));
amslAltitudeWidget.setAMSLAltitudeUnitTextSize(getResources().getDimension(R.dimen.uxsdk_amsl_altitude_unit_text_size));
amslAltitudeWidget.setAMSLAltitudeUnitTextBackground(customBackgroundDrawable);
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setAMSLAltitudeTitleText(@Nullable String text)` - Set text of the AMSL altitude title text view.
* `public void setAMSLAltitudeTitleTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the AMSL altitude title text view.
* `public void setAMSLAltitudeTitleTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the AMSL altitude title text view.
* `public void setAMSLAltitudeTitleTextColor(@ColorInt int color)` - Set the text color for the altitude title text view.
* `public ColorStateList getAltitudeTitleTextColors()` - Get current text color state list of the AMSL altitude title text view.
* `public int getAMSLAltitudeTitleTextColor()` - Get current text color of the AMSL altitude title text view.
* `public void setAMSLAltitudeTitleTextSize(@Dimension float textSize)` - Set the text size of the AMSL altitude title text view.
* `public float getAMSLAltitudeTitleTextSize()` - Get current text size of the AMSL altitude title text view.
* `public void setAMSLAltitudeTitleTextBackground(@Nullable Drawable drawable)` - Set the background for the AMSL altitude title text view.
* `public void setAMSLAltitudeTitleTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the AMSL altitude title text view.
* `public Drawable getAMSLAltitudeTitleTextBackground()` - Get current background of the AMSL altitude title text view.
* `public void setAMSLAltitudeValueTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the AMSL altitude value text view.
* `public void setAMSLAltitudeValueTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the AMSL altitude value text view.
* `public void setAMSLAltitudeValueTextColor(@ColorInt int color)` - Set the text color for the AMSL altitude value text view.
* `public ColorStateList getAMSLAltitudeValueTextColors()` - Get current text color state list of the AMSL altitude value text view.
* `public int getAMSLAltitudeValueTextColor()` - Get current text color of the AMSL altitude value text view.
* `public void setAMSLAltitudeValueTextSize(@Dimension float textSize)` - Set the text size of the AMSL altitude value text view.
* `public float getAMSLAltitudeValueTextSize()` - Get current text size of the AMSL altitude value text view.
* `public void setAMSLAltitudeValueTextBackground(@Nullable Drawable drawable)` - Set the background for the AMSL altitude value text view.
* `public void setAMSLAltitudeValueTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the AMSL altitude value text view.
* `public Drawable getAMSLAltitudeValueTextBackground()` - Get current background of the AMSL altitude value text view.
* `public void setAMSLAltitudeUnitTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the AMSL altitude unit text view.
* `public void setAMSLAltitudeUnitTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the AMSL altitude unit text view.
* `public void setAMSLAltitudeUnitTextColor(@ColorInt int color)` - Set the text color for the AMSL altitude unit text view.
* `public ColorStateList getAMSLAltitudeUnitTextColors()` - Get current text color state list of the AMSL altitude unit text view.
* `public int getAMSLAltitudeUnitTextColor()` - Get current text color of the AMSL altitude unit text view.
* `public void setAMSLAltitudeUnitTextSize(@Dimension float textSize)` - Set the text size of the AMSL altitude unit text view.
* `public float getAMSLAltitudeUnitTextSize()` - Get current text size of the AMSL altitude unit text view.
* `public void setAMSLAltitudeUnitTextBackground(@Nullable Drawable drawable)` - Set the background for the AMSL altitude unit text view.
* `public void setAMSLAltitudeUnitTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the AMSL altitude unit text view.
* `public Drawable getAMSLAltitudeUnitTextBackground()` - Get current background of the AMSL altitude unit text view.
</details>
