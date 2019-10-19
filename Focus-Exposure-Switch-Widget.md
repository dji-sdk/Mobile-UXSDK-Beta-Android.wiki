This widget can be used to switch the Control Mode between focus and exposure.
 * When in focus mode the [FPV Interaction Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/FPV-Interaction-Widget) will help change the focus point
 * When in exposure mode the [FPV Interaction Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/FPV-Interaction-Widget) will help change exposure/metering.

There are three states of the widget based on Control Mode. Tapping the widget will toggle between focus mode and exposure mode. 

 * <kbd>[[/images/widgets/focusexposureswitch/ic_auto_def.png|Auto Focus|width=50px]]</kbd> **Auto Focus Mode** - Widget state when Focus Mode is Auto and Control Mode is Auto Focus.
 * <kbd>[[/images/widgets/focusexposureswitch/ic_manual_def.png|manual Focus|width=50px]]</kbd> **Manual Focus Mode** - Widget state when Focus Mode is Manual and Control Mode is Manual Focus.
 * <kbd>[[/images/widgets/focusexposureswitch/ic_exposure_def.png|Exposure|width=50px]]</kbd> **Exposure/Metering Mode** - Widget state Control Mode is Exposure/Metering.

## Usage
```xml
<dji.ux.beta.widget.focusexposureswitch.FocusExposureSwitchWidget
       android:id="@+id/widget_focus_exposure_switch"
       android:layout_width="50dp"
       android:layout_height="50dp"/>
```
### Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example 
```xml 
<dji.ux.beta.widget.focusexposureswitch.FocusExposureSwitchWidget
       android:id="@+id/widget_focus_exposure_switch"
       android:layout_width="50dp"
       android:layout_height="50dp"
       android:background="@color/white"
       app:uxsdk_meteringDrawable="@drawable/ic_exposure"
       app:uxsdk_autoFocusDrawable="@drawable/ic_auto_focus"
       app:uxsdk_manualFocusDrawable="@drawable/ic_manual_focus"/>
```



| Auto Focus | Manual Focus | Exposure/Metering |
| --- | --- | --- |
| <kbd>[[/images/widgets/focusexposureswitch/ic_auto_cus.png\|Auto Custom\|width=50px]]</kbd> | <kbd>[[/images/widgets/focusexposureswitch/ic_manual_cus.png\|Manual Custom\|width=50px]]</kbd> | <kbd> [[/images/widgets/focusexposureswitch/ic_exposure_cus.png\|Exposure Custom\|width=50px]]</kbd> |


### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react.
* `uxsdk_manualFocusDrawable` - The drawable to indicate when the control mode is manual focus.
* `uxsdk_autoFocusDrawable` - The drawable to indicate when the control mode is auto focus.
* `uxsdk_meteringDrawable` - The drawable to indicate when the control mode is metering/exposure mode.
* `uxsdk_iconBackground` - The drawable to be used as the background of the icon.
</details>

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `void setCameraIndex(@NonNull CameraIndex cameraIndex)` - Set the camera index to which the widget should react.
* `@NonNull public CameraIndex getCameraIndex()` - Get the camera index to which the widget is reacting.
* `public void setManualFocusIcon(@DrawableRes int resourceId)` - Set the icon when control mode is Manual Focus.
* `public void setManualFocusIcon(@DrawableRes int resourceId)` - Set the icon when control mode is Manual Focus.
* `@Nullable public Drawable getManualFocusIcon()` - Get the icon when control mode is Manual Focus.
* `public void setAutoFocusIcon(@DrawableRes int resourceId)` - Set the icon when control mode is Auto Focus.
* `public void setAutoFocusIcon(@Nullable Drawable drawable)` - Set the icon when control mode is Auto Focus.
* `@Nullable public Drawable getAutoFocusIcon()` - Get the icon when control mode is Auto Focus.
* `public void setMeteringIcon(@DrawableRes int resourceId)` - Set the icon when control mode is Exposure/Metering .
* `public void setMeteringIcon(@Nullable Drawable drawable)` - Set the icon when control mode is Exposure/Metering.
* `@Nullable public Drawable getMeteringIcon()` - Get the icon when control mode is Exposure/Metering.
* `public void setIconBackground(@DrawableRes int resourceId)` - Set the icon background.
* `public void setIconBackground(@Nullable Drawable drawable)` - Set the icon background.
* `@Nullable public Drawable getIconBackground()` - Get the icon background.

</details>