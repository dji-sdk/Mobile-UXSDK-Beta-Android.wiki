Camera Config Aperture Widget shows the camera's current aperture.

<kbd>[[/images/widgets/cameraconfig/aperture/ic_aperture_default.png|Aperture|width=150px]]</kbd> 

## Usage
```xml
<dji.ux.beta.visualcamera.widget.cameraconfig.aperture.CameraConfigApertureWidget
        android:id="@+id/widget_camera_config_aperture"
        android:layout_width="wrap_content"
        android:layout_height="50dp" />
```
### Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example 
```xml 
<dji.ux.beta.visualcamera.widget.cameraconfig.aperture.CameraConfigApertureWidget
        android:id="@+id/widget_camera_config_aperture"
        android:layout_width="wrap_content"
        android:layout_height="50dp"
        android:background="@color/white"
        app:uxsdk_apertureTitleTextColor="@color/black"
        app:uxsdk_apertureValueTextColor="@color/uxsdk_red" />
```

### Java Example 
```java
CameraConfigApertureWidget cameraConfigApertureWidget = findViewById(R.id.widget_camera_config_aperture);
cameraConfigApertureWidget.setBackgroundColor(getResources().getColor(R.color.white));
cameraConfigApertureWidget.setApertureTitleTextColor(getResources().getColor(R.color.black));
cameraConfigApertureWidget.setApertureValueTextColor(getResources().getColor(R.color.uxsdk_red));
```


<kbd>[[/images/widgets/cameraconfig/aperture/ic_aperture_custom.png|Aperture|width=150px]]</kbd> 
### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react.
* `uxsdk_apertureTitleTextAppearance` - The text appearance of the title.
* `uxsdk_apertureTitleTextSize` - The text size of the title.
* `uxsdk_apertureTitleTextColor` - The text color of the title.
* `uxsdk_apertureTitleBackgroundDrawable` - The background of the title.
* `uxsdk_apertureValueTextAppearance` - The text appearance of the value.
* `uxsdk_apertureValueTextSize` - The text size of the value.
* `uxsdk_apertureValueTextColor` - The text color of the value.
* `uxsdk_apertureValueBackgroundDrawable` - The background of the value.
</details>

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `void setCameraIndex(@NonNull SettingDefinitions.CameraIndex cameraIndex)` - Set the camera index to which the widget should react.
* `@NonNull public SettingDefinitions.CameraIndex getCameraIndex()` - Get the camera index to which the widget is reacting
* `public void setApertureTitleTextAppearance(@StyleRes int textAppearance)` - Set the appearance of title text.
* `public void setApertureTitleTextColor(@NonNull ColorStateList colorStateList)` -  Set the color state list of the title text.
* `@NonNull public ColorStateList getApertureTitleTextColors()` - Get the color state list of the title text.
* `public void setApertureTitleTextColor(@ColorInt int color)` -  Set the color of the title text.
* `@ColorInt public int getApertureTitleTextColor()` -  Get the color of the title text.
* `public void setApertureTitleTextSize(@Dimension float textSize)` - Set the size of the title text.
* `@Dimension public float getApertureTitleTextSize()` - Get the current size of the title text.
* `public void setTitleBackground(@DrawableRes int resourceId)` - Set the background of the title text.
* `public void setApertureTitleTextBackground(@Nullable Drawable drawable)` - Set the background of the title text.
* `@Nullable public Drawable getApertureTitleTextBackground()` - Get the background of the title text.
* `public void setApertureValueTextAppearance(@StyleRes int textAppearance)` - Set the appearance of value text.
* `public void setApertureValueTextColor(@NonNull ColorStateList colorStateList)` -  Set the color state list of the value text.
* `@NonNull public ColorStateList getApertureValueTextColors()` - Get the color state list of the value text.
* `public void setApertureValueTextColor(@ColorInt int color)` -  Set the color of the value text.
* `@ColorInt public int getApertureValueTextColor()` -  Get the color of the value text.
* `public void setApertureValueTextSize(@Dimension float textSize)` - Set the size of the value text.
* `@Dimension public float getApertureValueTextSize()` - Get the current size of the value text.
* `public void setApertureValueTextBackground(@DrawableRes int resourceId)` - Set the background of the value text.
* `public void setApertureValueTextBackground(@Nullable Drawable drawable)` - Set the background of the value text.
* `@Nullable public Drawable getApertureValueTextBackground()` - Get the background of the value text.
</details>