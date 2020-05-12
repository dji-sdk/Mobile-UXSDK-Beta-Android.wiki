Focus Mode Widget will display the current focus mode. 
There are three types of Focus Modes based on the product. The widget will display the combination of modes supported by the product. The currently active focus mode will be highlighted in green color. Tapping the widget will toggle between focus modes. 
 * <kbd>[[/images/widgets/focusmode/ic_afc_default.png|AFC|width=50px]]</kbd> **Auto Focus Continuous** - Camera will continuously adjust focus based on target
 * <kbd>[[/images/widgets/focusmode/ic_af_default.png|AF|width=50px]]</kbd> **Auto Focus** - Camera will set focus to target automatically
 * <kbd>[[/images/widgets/focusmode/ic_m_default.png|MF|width=50px]]</kbd> **Manual Focus** - Camera focus can be manually adjusted

## Usage
```xml
<dji.ux.beta.cameracore.widget.focusmode.FocusModeWidget
        android:id="@+id/widget_focus_mode"
        android:layout_width="50dp"
        android:layout_height="50dp"/>
```
### Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example 
```xml 
<dji.ux.beta.cameracore.widget.focusmode.FocusModeWidget
        android:id="@+id/widget_focus_mode"
        android:background="@color/white"
        app:uxsdk_activeModeTextColor="@color/blue"
        app:uxsdk_inactiveModeTextColor="@color/black"
        android:layout_width="50dp"
        android:layout_height="50dp"/>
```

### Java Example 
```java
FocusModeWidget focusModeWidget = findViewById(R.id.widget_focus_mode);
focusModeWidget.setBackgroundColor(getResources().getColor(R.color.white));
focusModeWidget.setActiveModeTextColor(getResources().getColor(R.color.blue));
focusModeWidget.setInactiveModeTextColor(getResources().getColor(R.color.black));
```

<kbd>[[/images/widgets/focusmode/ic_afc_custom.png|MF|width=50px]]</kbd>

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_activeModeTextColor` - The color of the text for the mode currently active
* `uxsdk_inactiveModeTextColor` - The color of the text for the mode currently inactive
* `uxsdk_widgetTitleTextSize` - The size of the text
* `uxsdk_widgetTitleBackground` - The background of text
* `uxsdk_cameraIndex` - The camera index to which the widget should react
</details>

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `void setCameraIndex(@NonNull SettingDefinitions.CameraIndex cameraIndex)` - Set the camera index to which the widget should react.
* `void setActiveModeTextColor(@ColorInt int color)` - Set the color of the text for the mode currently active.
* `@ColorInt public int getActiveModeTextColor()` -  Get the color of the text for the mode currently active.
* `void setInactiveModeTextColor(@ColorInt int color)` - Set the color of the text for the mode currently inactive.
* `@ColorInt public int getInactiveModeTextColor()` -  Get the color of the text for the mode currently inactive.
* `void setTitleBackground(@DrawableRes int resourceId)` - Set the background of the text
* `@Nullable public Drawable getTitleBackground()` - Get the current background of the text
* `void setTitleTextSize(@Dimension float textSize)` - Set the size of the widget text
* `@Dimension public float getTitleTextSize()` - Get the current size of the widget text
</details>