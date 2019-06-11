The remote control signal widget shows the strength of the signal between the remote
control and the aircraft for all types of RCs. By default, an icon with 5 vertical bars represents the current signal strength
between the RC and the aircraft. 

[[/images/widgets/remotecontrolsignal/signalStrength.png|Remote Control Signal Strength|width=715px|height=82px]]

The RC icon also changes color based on the connectivity status of the product. By default, it turns red if the product is disconnected, 
and turns white if the product is connected.

[[/images/widgets/remotecontrolsignal/productConnection.gif|Widget change on product connection|width=177px|height=82px]]

## Usage
```xml
<dji.ux.beta.widget.remotecontrolsignal.RemoteControlSignalWidget
     android:id="@+id/widget_remote_control_signal"
     android:layout_width="38dp"
     android:layout_height="22dp"/>
```
The ideal dimension ratio for this widget is `19:11`.


## Customizations
The icons can be customized to match the style of the user's application. The customizations
can be done using attributes in XML or programmatically using the APIs.

### XML Example
```xml
<dji.ux.beta.widget.remotecontrolsignal.RemoteControlSignalWidget
     android:id="@+id/widget_remote_control_signal"
     android:layout_width="38dp"
     android:layout_height="22dp"
     app:uxsdk_rcIcon="@drawable/ic_custom_rc_icon"
     app:uxsdk_rcSignalIcon="@drawable/ic_custom_signal_strength_level_list"
     app:uxsdk_connectionStateIconColor="@color/blue"/>
```

[[/images/widgets/remotecontrolsignal/rcCustomizations.gif|Remote Control Signal Widget Customizations|width=177px|height=82px]]

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_connectionStateIconColor` - The color used for the RC display icon in the disconnected state.
* `uxsdk_rcIcon` - The drawable used as the RC display icon.
* `uxsdk_rcSignalIcon` - The drawable used to display the signal strength, ideally a level-list drawable like the following.
```xml
<?xml version="1.0" encoding="utf-8"?>
<level-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:maxLevel="0" android:drawable="@drawable/ic_custom_signal_level_0" />
    <item android:maxLevel="20" android:drawable="@drawable/ic_custom_signal_level_1" />
    <item android:maxLevel="40" android:drawable="@drawable/ic_custom_signal_level_2" />
    <item android:maxLevel="60" android:drawable="@drawable/ic_custom_signal_level_3" />
    <item android:maxLevel="80" android:drawable="@drawable/ic_custom_signal_level_4" />
    <item android:maxLevel="100" android:drawable="@drawable/ic_custom_signal_level_5" />
</level-list>
```
</details>

### Java Example
```java
RemoteControlSignalWidget remoteControlSignalWidget = findViewById(R.id.widget_remote_control_signal);
remoteControlSignalWidget.setRemoteControlIcon(R.drawable.ic_custom_rc_icon);
remoteControlSignalWidget.setRemoteControlIconBackground(customBackgroundDrawable);
remoteControlSignalWidget.setRCSignalIcon(customLevelListSignalStrengthDrawable);
remoteControlSignalWidget.setRCSignalIconBackground(R.drawable.custom_background);
remoteControlSignalWidget.setConnectionStateIconColor(getResources().getColor(R.color.blue));
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setRemoteControlIcon(@DrawableRes int resourceId)` - Set the resource ID for the remote control icon.
* `public void setRemoteControlIcon(@Nullable Drawable icon)` - Set the drawable resource for the remote control icon.
* `public Drawable getRemoteControlIcon()` - Get the drawable resource for the remote control icon.
* `public void setRemoteControlIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the remote control icon's background.
* `public void setRemoteControlIconBackground(@Nullable Drawable background)` - Set the drawable resource for the remote control icon's background.
* `public Drawable getRemoteControlIconBackground()` - Get the background drawable resource for the remote control icon.
* `public void setRCSignalIcon(@DrawableRes int resourceId)` - Set the resource ID for the RC signal icon.
* `public void setRCSignalIcon(@Nullable Drawable icon)` - Set the drawable resource for the RC signal icon.
* `public Drawable getRCSignalIcon()` - Get the drawable resource for the RC signal icon.
* `public void setRCSignalIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the RC signal icon's background.
* `public void setRCSignalIconBackground(@Nullable Drawable background)` - Set the drawable resource for the RC signal icon's background.
* `public Drawable getRCSignalIconBackground()` - Get the background drawable for the RC signal icon.
* `public void setConnectionStateIconColor(@ColorInt int color)` - Set the color for the RC icon in the disconnected state.
</details>