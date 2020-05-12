Auto Exposure Lock will display the current status of Exposure Lock. 
Tapping on the widget will engage/disengage the exposure lock. The widget has two states
 * <kbd>[[/images/widgets/aelock/ic_ae_unlock_default.png|AE Unlock|width=50px]]</kbd> **Auto Exposure Unlocked** - The exposure settings vary based on the lighting conditions in front of the camera
 * <kbd>[[/images/widgets/aelock/ic_ae_lock_default.png|AE Lock|width=50px]]</kbd> **Auto Exposure Locked** - The exposure settings will be maintained irrespective of the lighting conditions in front of the camera

## Usage
```xml
<dji.ux.beta.cameracore.widget.autoexposurelock.AutoExposureLockWidget
        android:id="@+id/widget_auto_exposure_lock"
        android:layout_width="50dp"
        android:layout_height="50dp"/>
```
### Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example 
```xml 
<dji.ux.beta.cameracore.widget.autoexposurelock.AutoExposureLockWidget
        android:id="@+id/widget_auto_exposure_lock"
        android:layout_width="50dp"
        android:layout_height="50dp"
        android:background="@color/white"
        app:uxsdk_autoExposureLockDrawableTint="@color/green"
        app:uxsdk_autoExposureUnlockDrawableTint="@color/black"
        app:uxsdk_widgetTitleTextColor="@color/black" />
```

### Java Example
```java
AutoExposureLockWidget autoExposureLockWidget = findViewById(R.id.widget_auto_exposure_lock);
autoExposureLockWidget.setBackgroundColor(Color.White);
autoExposureLockWidget.setTitleTextColor(Color.Black);
autoExposureLockWidget.setAutoExposureUnlockIconTint(Color.Black);
autoExposureLockWidget.setAutoExposureLockIconTint(Color.Green);
```

[[/images/widgets/aelock/ic_ae_lock_custom.png|AE Unlock|width=50px]]
[[/images/widgets/aelock/ic_ae_unlock_custom.png|AE Unlock|width=50px]]
### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_widgetTitleTextAppearance` - The appearance of the text in widget's title
* `uxsdk_widgetTitleTextSize` - The size of the text in widget's title
* `uxsdk_widgetTitleTextColor` - The color of the text in widget's title
* `uxsdk_widgetTitleBackground` - The background of the widget's title
* `uxsdk_cameraIndex` - The camera index to which the widget should react
* `uxsdk_autoExposureLockDrawableTint` - The drawable tint when the exposure settings are locked
* `uxsdk_autoExposureUnlockDrawableTint` - The drawable tint when the exposure settings are unlocked
* `uxsdk_autoExposureLockDrawable` - The drawable to be shown when the exposure settings are locked
* `uxsdk_autoExposureUnlockDrawable` - The drawable to be shown when the exposure settings are unlocked
</details>

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `void setCameraIndex(@NonNull SettingDefinitions.CameraIndex cameraIndex)` - Set the camera index to which the widget should react.
* `public void setTitleTextColor(@NonNull ColorStateList colorStateList)` - Set the color state list for widget title text
* `public void setTitleTextColor(@ColorInt int color)` - Set the color of the widget title text
* `@Nullable public ColorStateList getTitleTextColors()` - Get the current color state list of widget title text
* `@ColorInt public int getTitleTextColor()` - Get the current text color of widget title text
* `public void setTitleTextAppearance(@StyleRes int textAppearance)` - Set the text appearance of the widget title text
* `public void setTitleTextSize(@Dimension float textSize)` - set the text size of widget title
* `@Dimension public float getTitleTextSize()` - get text size of the widget title
* `public void setTitleBackground(@DrawableRes int resourceId)` - Set the background of the title
* `public void setTitleBackground(@Nullable Drawable drawable)` - Set the background of the title
* `@Nullable public Drawable getTitleBackground()` - Get the background of the title
* `public void setAutoExposureLockIcon(@DrawableRes int resourceId)` - Set the drawable to be shown when exposure settings are locked
* `public void setAutoExposureLockIcon(@Nullable Drawable drawable)` - Set the drawable to be shown when exposure settings are locked
* `@Nullable public Drawable getAutoExposureLockDrawable()` - Get the drawable currently shown when exposure settings are locked
* `public void setAutoExposureUnlockIcon(@DrawableRes int resourceId)` - Set the drawable to be shown when exposure settings are unlocked
* `public void setAutoExposureUnlockIcon(@Nullable Drawable drawable)` - Set the drawable to be shown when exposure settings are unlocked
* `@Nullable public Drawable getAutoExposureUnlockDrawable()` - Get the drawable currently shown when exposure settings are unlocked
* `public void setIconBackground(@DrawableRes int resourceId)` - Set the background of the icon
* `public void setIconBackground(@Nullable Drawable drawable)` - Set the background of the icon
* `@Nullable public Drawable getIconBackground()` - Get the background of the icon
* `public void setAutoExposureUnlockIconTint(@ColorInt int color)` - Set the drawable tint when the exposure settings are unlocked
* `public void setAutoExposureUnlockIconTint(@Nullable ColorStateList colorStateList)` - Set the drawable tint when the exposure settings are unlocked
* `@Nullable public ColorStateList getAutoExposureUnlockIconTint()` - Get the drawable tint when the exposure settings are unlocked
* `public void setAutoExposureLockIconTint(@ColorInt int color)` - Set the drawable tint when the exposure settings are locked
* `public void setAutoExposureLockIconTint(@Nullable ColorStateList colorStateList)` - Set the drawable tint when the exposure settings are locked
* `@Nullable public ColorStateList getAutoExposureLockIconTint()` - Get the drawable tint when the exposure settings are locked

</details>