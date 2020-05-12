Camera Config Exposure Value Widget shows the camera's current exposure compensation.

<kbd>[[/images/widgets/cameraconfig/ev/ic_ev_def2.png|EV|width=100px]]</kbd> 

## Usage
```xml
<dji.ux.beta.visualcamera.widget.cameraconfig.ev.CameraConfigEVWidget
        android:id="@+id/widget_camera_config_ev"
        android:layout_width="wrap_content"
        android:layout_height="50dp" />
```
### Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example 
```xml 
<dji.ux.beta.visualcamera.widget.cameraconfig.ev.CameraConfigEVWidget
        android:id="@+id/widget_camera_config_ev"
        android:layout_width="wrap_content"
        android:layout_height="50dp" 
        android:background="@color/white"
        app:uxsdk_evTitleTextColor="@color/black"
        app:uxsdk_evValueTextColor="@color/uxsdk_blue"/>
```
<kbd>[[/images/widgets/cameraconfig/ev/ic_ev_custom.png|EV|width=100px]]</kbd> 

### Java Example 
```java
CameraConfigEVWidget cameraConfigEVWidget = findViewById(R.id.widget_camera_config_ev);
cameraConfigEVWidget.setBackgroundColor(getResources().getColor(R.color.white));
cameraConfigEVWidget.setEVTitleTextColor(getResources().getColor(R.color.black));
cameraConfigEVWidget.setEVValueTextColor(getResources().getColor(R.color.uxsdk_blue));
```

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react.
* `uxsdk_evTitleTextAppearance` - The text appearance of the title.
* `uxsdk_evTitleTextSize` - The text size of the title.
* `uxsdk_evTitleTextColor` - The text color of the title.
* `uxsdk_evTitleBackgroundDrawable` - The background of the title.
* `uxsdk_evValueTextAppearance` - The text appearance of the value.
* `uxsdk_evValueTextSize` - The text size of the value.
* `uxsdk_evValueTextColor` - The text color of the value.
* `uxsdk_evValueBackgroundDrawable` - The background of the value.
</details>

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `void setCameraIndex(@NonNull SettingDefinitions.CameraIndex cameraIndex)` - Set the camera index to which the widget should react.
* `@NonNull public SettingDefinitions.CameraIndex getCameraIndex()` - Get the camera index to which the widget is reacting
* `public void setEVTitleTextAppearance(@StyleRes int textAppearance)` - Set the appearance of title text.
* `public void setEVTitleTextColor(@NonNull ColorStateList colorStateList)` -  Set the color state list of the title text.
* `@NonNull public ColorStateList getEVTitleTextColors()` - Get the color state list of the title text.
* `public void setEVTitleTextColor(@ColorInt int color)` -  Set the color of the title text.
* `@ColorInt public int getEVTitleTextColor()` -  Get the color of the title text.
* `public void setEVTitleTextSize(@Dimension float textSize)` - Set the size of the title text.
* `@Dimension public float getEVTitleTextSize()` - Get the current size of the title text.
* `public void setTitleBackground(@DrawableRes int resourceId)` - Set the background of the title text.
* `public void setEVTitleTextBackground(@Nullable Drawable drawable)` - Set the background of the title text.
* `@Nullable public Drawable getEVTitleTextBackground()` - Get the background of the title text.
* `public void setEVValueTextAppearance(@StyleRes int textAppearance)` - Set the appearance of value text.
* `public void setEVValueTextColor(@NonNull ColorStateList colorStateList)` -  Set the color state list of the value text.
* `@NonNull public ColorStateList getEVValueTextColors()` - Get the color state list of the value text.
* `public void setEVValueTextColor(@ColorInt int color)` -  Set the color of the value text.
* `@ColorInt public int getEVValueTextColor()` -  Get the color of the value text.
* `public void setEVValueTextSize(@Dimension float textSize)` - Set the size of the value text.
* `@Dimension public float getEVValueTextSize()` - Get the current size of the value text.
* `public void setEVValueTextBackground(@DrawableRes int resourceId)` - Set the background of the value text.
* `public void setEVValueTextBackground(@Nullable Drawable drawable)` - Set the background of the value text.
* `@Nullable public Drawable getEVValueTextBackground()` - Get the background of the value text.
</details>