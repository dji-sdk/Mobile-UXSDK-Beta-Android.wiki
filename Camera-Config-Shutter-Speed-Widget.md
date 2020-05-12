Camera Config Shutter Speed Widget shows the camera's current shutter speed.

<kbd>[[/images/widgets/cameraconfig/shutter/ic_shutter_default.png|Shutter|width=150px]]</kbd> 


## Usage
```xml
<dji.ux.beta.visualcamera.widget.cameraconfig.shutter.CameraConfigShutterWidget
        android:id="@+id/widget_camera_config_shutter"
        android:layout_width="wrap_content"
        android:layout_height="50dp" />
```
### Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example 
```xml 
<dji.ux.beta.visualcamera.widget.cameraconfig.shutter.CameraConfigShutterWidget
        android:id="@+id/widget_camera_config_shutter"
        android:layout_width="wrap_content"
        android:layout_height="50dp"
        android:background="@color/white"
        app:uxsdk_shutterTitleTextColor="@color/black"
        app:uxsdk_shutterValueTextColor="@color/uxsdk_red" />
```

### Java Example 
```java
CameraConfigShutterWidget cameraConfigShutterWidget = findViewById(R.id.widget_camera_config_shutter);
cameraConfigShutterWidget.setBackgroundColor(getResources().getColor(R.color.white));
cameraConfigShutterWidget.setShutterTitleTextColor(getResources().getColor(R.color.black));
cameraConfigShutterWidget.setShutterValueTextColor(getResources().getColor(R.color.uxsdk_red));
```


<kbd>[[/images/widgets/cameraconfig/shutter/ic_shutter_custom.png|Shutter|width=150px]]</kbd> 
### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react.
* `uxsdk_shutterTitleTextAppearance` - The text appearance of the title.
* `uxsdk_shutterTitleTextSize` - The text size of the title.
* `uxsdk_shutterTitleTextColor` - The text color of the title.
* `uxsdk_shutterTitleBackgroundDrawable` - The background of the title.
* `uxsdk_shutterValueTextAppearance` - The text appearance of the value.
* `uxsdk_shutterValueTextSize` - The text size of the value.
* `uxsdk_shutterValueTextColor` - The text color of the value.
* `uxsdk_shutterValueBackgroundDrawable` - The background of the value.
</details>

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `void setCameraIndex(@NonNull SettingDefinitions.CameraIndex cameraIndex)` - Set the camera index to which the widget should react.
* `@NonNull public SettingDefinitions.CameraIndex getCameraIndex()` - Get the camera index to which the widget is reacting
* `public void setShutterTitleTextAppearance(@StyleRes int textAppearance)` - Set the appearance of title text.
* `public void setShutterTitleTextColor(@NonNull ColorStateList colorStateList)` -  Set the color state list of the title text.
* `@NonNull public ColorStateList getShutterTitleTextColors()` - Get the color state list of the title text.
* `public void setShutterTitleTextColor(@ColorInt int color)` -  Set the color of the title text.
* `@ColorInt public int getShutterTitleTextColor()` -  Get the color of the title text.
* `public void setShutterTitleTextSize(@Dimension float textSize)` - Set the size of the title text.
* `@Dimension public float getShutterTitleTextSize()` - Get the current size of the title text.
* `public void setTitleBackground(@DrawableRes int resourceId)` - Set the background of the title text.
* `public void setShutterTitleTextBackground(@Nullable Drawable drawable)` - Set the background of the title text.
* `@Nullable public Drawable getShutterTitleTextBackground()` - Get the background of the title text.
* `public void setShutterValueTextAppearance(@StyleRes int textAppearance)` - Set the appearance of value text.
* `public void setShutterValueTextColor(@NonNull ColorStateList colorStateList)` -  Set the color state list of the value text.
* `@NonNull public ColorStateList getShutterValueTextColors()` - Get the color state list of the value text.
* `public void setShutterValueTextColor(@ColorInt int color)` -  Set the color of the value text.
* `@ColorInt public int getShutterValueTextColor()` -  Get the color of the value text.
* `public void setShutterValueTextSize(@Dimension float textSize)` - Set the size of the value text.
* `@Dimension public float getShutterValueTextSize()` - Get the current size of the value text.
* `public void setShutterValueTextBackground(@DrawableRes int resourceId)` - Set the background of the value text.
* `public void setShutterValueTextBackground(@Nullable Drawable drawable)` - Set the background of the value text.
* `@Nullable public Drawable getShutterValueTextBackground()` - Get the background of the value text.
</details>