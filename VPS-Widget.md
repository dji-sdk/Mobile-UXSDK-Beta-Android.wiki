The VPS widget shows the status of the vision positioning system as well as the height of the aircraft as 
received from the vision positioning system if available. This uses the unit set in the global preferences
and the UNIT_TYPE UXKey and defaults to meters.

The icon shows if the vision positioning system is enabled or disabled and the value text shows the height if available.

[[/images/widgets/vps/vps.gif|VPSWidget|width=372px|height=80px]]

## Usage
```xml
<dji.ux.beta.core.widget.vps.VPSWidget
    android:id="@+id/widget_vps"
    android:layout_width="284dp"
    android:layout_height="64dp"/>
```
The ideal dimension ratio for this widget is `81:16`.

## Customizations
The UI elements can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.core.widget.vps.VPSWidget
    android:id="@+id/widget_vps"
    android:layout_width="284dp"
    android:layout_height="64dp"
    android:background="@color/blue"
    app:uxsdk_vpsTitleTextAppearance="@style/CustomTheme"
    app:uxsdk_vpsTitleBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_vpsTitleTextColor="@color/black"
    app:uxsdk_vpsTitleTextSize="40sp"
    app:uxsdk_vpsValueTextAppearance="@style/CustomTheme"
    app:uxsdk_vpsValueBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_vpsValueTextSize="40sp"
    app:uxsdk_vpsUnitTextAppearance="@style/CustomTheme"
    app:uxsdk_vpsUnitBackgroundDrawable="@drawable/custom_drawable"
    app:uxsdk_vpsUnitTextColor="@color/black"
    app:uxsdk_vpsUnitTextSize="40sp"
    app:uxsdk_vpsValueEnabledTextColor="@color/green"
    app:uxsdk_vpsValueDisabledTextColor="@color/orange"
    app:uxsdk_vpsDisabledIcon="@drawable/ic_custom_vps_disabled"
    app:uxsdk_vpsEnabledIcon="@drawable/ic_custom_vps_enabled"/>
```
[[/images/widgets/vps/customizedVPS.gif|VPSWidget|width=372px|height=80px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_vpsTitleTextAppearance` - The text appearance of the vision positioning system status title text view.
* `uxsdk_vpsTitleTextSize` - The text size of the vision positioning system status title text view.
* `uxsdk_vpsTitleTextColor` - The text color of the vision positioning system status title text view.
* `uxsdk_vpsTitleBackgroundDrawable` - The drawable for the background of the vision positioning system status title text view.
* `uxsdk_vpsValueTextAppearance` - The text appearance of the vision positioning system status value text view.
* `uxsdk_vpsValueTextSize` - The text size of the vision positioning system status value text view.
* `uxsdk_vpsValueEnabledTextColor` - The text color of the vision positioning system enabled value text view.
* `uxsdk_vpsValueDisabledTextColor` - The text color of the vision positioning system disabled value text view.
* `uxsdk_vpsValueBackgroundDrawable` - The drawable for the background of the vision positioning system status value text view.
* `uxsdk_vpsUnitTextAppearance` - The text appearance of the vision positioning system status unit text view.
* `uxsdk_vpsUnitTextSize` - The text size of the vision positioning system status unit text view.
* `uxsdk_vpsUnitTextColor` - The text color of the vision positioning system status unit text view.
* `uxsdk_vpsUnitBackgroundDrawable` - The drawable for the background of the vision positioning system status unit text view.
* `uxsdk_vpsEnabledIcon` - The drawable for the vision positioning system enabled icon.
* `uxsdk_vpsDisabledIcon` - The drawable for the vision positioning system disabled icon.
</details>

### Java Example
```java
VPSWidget vpsWidget = findViewById(R.id.widget_vps);
vpsWidget.setVPSTitleTextAppearance(R.style.CustomTheme);
vpsWidget.setVPSTitleTextColor(getResources().getColor(R.color.black));
vpsWidget.setVPSTitleTextSize(40f);
vpsWidget.setVPSTitleTextBackground(customBackgroundDrawable);
vpsWidget.setVPSValueTextAppearance(R.style.CustomTheme);
vpsWidget.setVPSValueEnabledTextColor(getResources().getColor(R.color.black));
vpsWidget.setVPSValueDisabledTextColor(getResources().getColor(R.color.orange));
vpsWidget.setVPSValueTextSize(40f);
vpsWidget.setVPSValueTextBackground(customBackgroundDrawable);
vpsWidget.setVPSUnitTextAppearance(R.style.CustomTheme);
vpsWidget.setVPSUnitTextColor(getResources().getColor(R.color.black));
vpsWidget.setVPSUnitTextSize(40f);
vpsWidget.setVPSUnitTextBackground(customBackgroundDrawable);
vpsWidget.setVPSEnabledIcon(R.drawable.ic_vps_enabled);
vpsWidget.setVPSDisabledIcon(customVPSDisabledIcon);
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setVPSTitleTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the vision positioning system status title text view.
* `public void setVPSTitleTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the vision positioning system status title text view.
* `public void setVPSTitleTextColor(@ColorInt int color)` - Set the text color for the vision positioning system status title text view.
* `public ColorStateList getVPSTitleTextColors()` - Get current text color state list of the vision positioning system status title text view.
* `public int getVPSTitleTextColor()` - Get current text color of the vision positioning system status title text view.
* `public void setVPSTitleTextSize(@Dimension float textSize)` - Set the text size of the vision positioning system status title text view.
* `public float getVPSTitleTextSize()` - Get current text size of the vision positioning system status title text view.
* `public void setVPSTitleTextBackground(@Nullable Drawable drawable)` - Set the background for the vision positioning system status title text view.
* `public void setVPSTitleTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the vision positioning system status title text view.
* `public Drawable getVPSTitleTextBackground()` - Get current background of the vision positioning system status title text view.
* `public void setVPSEnabledIcon(@DrawableRes int resourceId)` - Set the resource ID for the vision positioning system enabled icon.
* `public void setVPSEnabledIcon(@Nullable Drawable icon)` - Set the drawable resource for the vision positioning system enabled icon.
* `public void setVPSDisabledIcon(@DrawableRes int resourceId)` - Set the resource ID for the vision positioning system disabled icon.
* `public void setVPSDisabledIcon(@Nullable Drawable icon)` - Set the drawable resource for the vision positioning system disabled icon.
* `public Drawable getVPSEnabledIcon()` - Get the drawable resource for the vision positioning system enabled icon.
* `public Drawable getVPSDisabledIcon()` - Get the drawable resource for the vision positioning system disabled icon.
* `public void setVPSIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the vision positioning system icon's background.
* `public void setVPSIconBackground(@Nullable Drawable background)` - Set the drawable resource for the vision positioning system icon's background.
* `public Drawable getVPSIconBackground()` - Get the background drawable resource for the vision positioning system icon.
* `public void setVPSValueTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the vision positioning system status value text view.
* `public void setVPSValueEnabledTextColor(@ColorInt int color)` - Set the text color for the vision positioning system status enabled value text view.
* `public int getVPSValueEnabledTextColor()` - Get current text color of the vision positioning system status enabled value text view.
* `public void setVPSValueDisabledTextColor(@ColorInt int color)` - Set the text color for the vision positioning system status disabled value text view.
* `public int getVPSValueDisabledTextColor()` - Get current text color of the vision positioning system status disabled value text view.
* `public void setVPSValueTextSize(@Dimension float textSize)` - Set the text size of the vision positioning system status value text view.
* `public float getVPSValueTextSize()` - Get current text size of the vision positioning system status value text view.
* `public void setVPSValueTextBackground(@Nullable Drawable drawable)` - Set the background for the vision positioning system status value text view.
* `public void setVPSValueTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the vision positioning system status value text view.
* `public Drawable getVPSValueTextBackground()` - Get current background of the vision positioning system status value text view.
* `public void setVPSUnitTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the vision positioning system status unit text view.
* `public void setVPSUnitTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the vision positioning system status  unit text view.
* `public void setVPSUnitTextColor(@ColorInt int color)` - Set the text color for the vision positioning system status unit text view.
* `public ColorStateList getVPSUnitTextColors()` - Get current text color state list of the vision positioning system status unit text view.
* `public int getVPSUnitTextColor()` - Get current text color of the vision positioning system status unit text view.
* `public void setVPSUnitTextSize(@Dimension float textSize)` - Set the text size of the vision positioning system status unit text view.
* `public float getVPSUnitTextSize()` - Get current text size of the vision positioning system status unit text view.
* `public void setVPSUnitTextBackground(@Nullable Drawable drawable)` - Set the background for the vision positioning system status unit text view.
* `public void setVPSUnitTextBackground(@DrawableRes int resourceId)` - Set the resource ID for the background of the vision positioning system status unit text view.
* `public Drawable getVPSUnitTextBackground()` - Get current background of the vision positioning system status unit text view.

</details>