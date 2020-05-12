Camera Config White Balance Widget shows the camera's current white balance.

<kbd>[[/images/widgets/cameraconfig/wb/ic_wb_default.png|AFC|width=150px]]</kbd> 


## Usage
```xml
<dji.ux.beta.visualcamera.widget.cameraconfig.wb.CameraConfigWBWidget
        android:id="@+id/widget_camera_config_wb"
        android:layout_width="wrap_content"
        android:layout_height="50dp" />
```
### Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example 
```xml 
<dji.ux.beta.visualcamera.widget.cameraconfig.wb.CameraConfigWBWidget
        android:id="@+id/widget_camera_config_wb"
        android:layout_width="wrap_content"
        android:layout_height="50dp"
        android:background="@color/white"
        app:uxsdk_wbTitleTextColor="@color/blue"
        app:uxsdk_wbValueTextColor="@color/uxsdk_red" />
```

### Java Example 
```java
CameraConfigWBWidget cameraConfigWBWidget = findViewById(R.id.widget_camera_config_wb);
cameraConfigWBWidget.setBackgroundColor(getResources().getColor(R.color.white));
cameraConfigWBWidget.setWBTitleTextColor(getResources().getColor(R.color.blue));
cameraConfigWBWidget.setWBTextColor(getResources().getColor(R.color.uxsdk_red));
```


<kbd>[[/images/widgets/cameraconfig/wb/ic_wb_custom.png|AFC|width=150px]]</kbd> 

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react.
* `uxsdk_wbTitleTextAppearance` - The text appearance of the title.
* `uxsdk_wbTitleTextSize` - The text size of the title.
* `uxsdk_wbTitleTextColor` - The text color of the title.
* `uxsdk_wbTitleBackgroundDrawable` - The background of the title.
* `uxsdk_wbValueTextAppearance` - The text appearance of the value.
* `uxsdk_wbValueTextSize` - The text size of the value.
* `uxsdk_wbValueTextColor` - The text color of the value.
* `uxsdk_wbValueBackgroundDrawable` - The background of the value.
</details>

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setCameraIndex(@NonNull SettingDefinitions.CameraIndex cameraIndex)` - Set the camera index to which the widget should react.
* `@NonNull public SettingDefinitions.CameraIndex getCameraIndex()` - Get the camera index to which the widget is reacting
* `public void setWBTitleTextAppearance(@StyleRes int textAppearance)` - Set the appearance of title text.
* `public void setWBTitleTextColor(@NonNull ColorStateList colorStateList)` -  Set the color state list of the title text.
* `@NonNull public ColorStateList getWBTitleTextColors()` - Get the color state list of the title text.
* `public void setWBTitleTextColor(@ColorInt int color)` -  Set the color of the title text.
* `@ColorInt public int getWBTitleTextColor()` -  Get the color of the title text.
* `public void setWBTitleTextSize(@Dimension float textSize)` - Set the size of the title text.
* `@Dimension public float getWBTitleTextSize()` - Get the current size of the title text.
* `public void setTitleBackground(@DrawableRes int resourceId)` - Set the background of the title text.
* `public void setWBTitleTextBackground(@Nullable Drawable drawable)` - Set the background of the title text.
* `@Nullable public Drawable getWBTitleTextBackground()` - Get the background of the title text.
* `public void setWBValueTextAppearance(@StyleRes int textAppearance)` - Set the appearance of value text.
* `public void setWBValueTextColor(@NonNull ColorStateList colorStateList)` -  Set the color state list of the value text.
* `@NonNull public ColorStateList getWBValueTextColors()` - Get the color state list of the value text.
* `public void setWBValueTextColor(@ColorInt int color)` -  Set the color of the value text.
* `@ColorInt public int getWBValueTextColor()` -  Get the color of the value text.
* `public void setWBValueTextSize(@Dimension float textSize)` - Set the size of the value text.
* `@Dimension public float getWBValueTextSize()` - Get the current size of the value text.
* `public void setWBValueTextBackground(@DrawableRes int resourceId)` - Set the background of the value text.
* `public void setWBValueTextBackground(@Nullable Drawable drawable)` - Set the background of the value text.
* `@Nullable public Drawable getWBValueTextBackground()` - Get the background of the value text.
</details>