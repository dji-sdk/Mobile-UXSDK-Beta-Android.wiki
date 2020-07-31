Widget that displays an icon representing whether there are any aircraft nearby and how likely a collision is. The icon is shown in different colors representing the current AirSenseWarningLevel. The widget will be hidden on devices that do not have [DJI AirSense](https://www.dji.com/flysafe/airsense) installed. The icon is gray when no airplanes are nearby, and adds the text "N/A" when no product is connected.

[[/images/widgets/airsense/airsense-widget.gif|AirSense Widget]]

When the warning level is at [AirSenseWarningLevel](https://developer.dji.com/api-reference/android-api/Components/FlightController/DJIAirSenseSystemInformation.html#djiairsensewarninglevel_inline).LEVEL_0 or above, a warning dialog will appear. This warning dialog contains a warning message, an option to never show the dialog again, and a link to an additional dialog with AirSense Terms and Conditions for the user to agree to.

[[/images/widgets/airsense/warning-dialog.png|Warning Dialog|width=250px]]

[[/images/widgets/airsense/terms-dialog.png|Terms and Conditions Dialog|width=320px]]

When the warning level is at [AirSenseWarningLevel](https://developer.dji.com/api-reference/android-api/Components/FlightController/DJIAirSenseSystemInformation.html#djiairsensewarninglevel_inline).LEVEL_2 or above, a WarningMessage is sent to suggest that the user should descend immediately. To react to all WarningMessages sent by all widgets including the AirSenseWidget, listen to MessagingKeys.SEND_WARNING_MESSAGE.

## **AirSenseStatus states**
|Image|State|Description|
|---|---|---|
|[[/images/widgets/airsense/ic_topbar_adsb_disconnected.png\|Disconnected\|width=60px]] | `DISCONNECTED` | There is no product connected.|
|[[/images/widgets/airsense/ic_topbar_adsb_gray.png\|No Airplanes Nearby\|width=60px]] | `NO_AIRPLANES_NEARBY` | A product that has DJI AirSense is connected and no airplanes are nearby.|
|[[/images/widgets/airsense/ic_topbar_adsb_white.png\|Warning Level 0\|width=60px]] | `WARNING_LEVEL_0` | A product that has DJI AirSense is connected and the system detects an airplane but the DJI aircraft is either far away from the airplane or is in the opposite direction of the airplane's heading.|
|[[/images/widgets/airsense/ic_topbar_adsb_blue.png\|Warning Level 1\|width=60px]] | `WARNING_LEVEL_1` | A product that has DJI AirSense is connected and the system detects an airplane. The probability that it will pass through the location of the DJI aircraft is considered low.|
|[[/images/widgets/airsense/ic_topbar_adsb_yellow.png\|Warning Level 2\|width=60px]] | `WARNING_LEVEL_2` | A product that has DJI AirSense is connected and the system detects an airplane. The probability that it will pass through the location of the DJI aircraft is considered medium.|
|[[/images/widgets/airsense/ic_topbar_adsb_red.png\|Warning Level 3\|width=60px]] | `WARNING_LEVEL_3` | A product that has DJI AirSense is connected and the system detects an airplane. The probability that it will pass through the location of the DJI aircraft is considered high.|
|[[/images/widgets/airsense/airsense-widget-warning-level-4.gif\|Warning Level 4\|width=60px]] | `WARNING_LEVEL_4` | A product that has DJI AirSense is connected and the system detects an airplane. The probability that it will pass through the location of the DJI aircraft is very high.|

## Usage
```xml
<dji.ux.beta.core.widget.airsense.AirSenseWidget
    android:id="@+id/widget_air_sense"
    android:layout_width="22dp"
    android:layout_height="wrap_content" />
```
The ideal dimension ratio for this widget is 37:32.

## Customizations
The UI elements can be customized to match the style of the user's application. The customizations can be done using attributes in XML or programmatically using the APIs.

### XML Example
```xml
<dji.ux.beta.core.widget.airsense.AirSenseWidget
    android:id="@+id/widget_air_sense"
    android:layout_width="22dp"
    android:layout_height="wrap_content"
    app:uxsdk_airSenseConnectedStateIcon="@drawable/ic_airplanemode_active_white_24dp"
    app:uxsdk_airSenseDisconnectedStateIcon="@drawable/ic_airplanemode_inactive_white_24dp"
    app:uxsdk_airSenseIconDisconnectedTint="@color/red"
    app:uxsdk_airSenseIconNoAirplanesNearbyTint="@color/orange"
    app:uxsdk_airSenseIconWarningLevel0Tint="@color/yellow"
    app:uxsdk_airSenseIconWarningLevel1Tint="@color/green"
    app:uxsdk_airSenseIconWarningLevel2Tint="@color/blue"
    app:uxsdk_airSenseIconWarningLevel3Tint="@color/purple"
    app:uxsdk_airSenseIconWarningLevel4Tint="@color/pink"
    app:uxsdk_warningDialogTheme="@style/AirSenseTheme"
    app:uxsdk_checkBoxTextColor="@color/white"
    app:uxsdk_termsLinkTextColor="@color/pink" />
```

[[/images/widgets/airsense/airsense-widget-custom.gif|Customized AirSense Widget]]

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_airSenseConnectedStateIcon` - The icon that is displayed when a product is connected.
* `uxsdk_airSenseDisconnectedStateIcon` - The icon that is displayed when no product is connected.
* `uxsdk_airSenseIconBackground` - The background of the AirSense icon.
* `uxsdk_airSenseIconDisconnectedTint` - The tint color of the AirSense icon when the AirSenseStatus is DISCONNECTED.
* `uxsdk_airSenseIconNoAirplanesNearbyTint` - The tint color of the AirSense icon when the AirSenseStatus is NO_AIRPLANES_NEARBY.
* `uxsdk_airSenseIconWarningLevel0Tint` - The tint color of the AirSense icon when the AirSenseStatus is WARNING_LEVEL_0.
* `uxsdk_airSenseIconWarningLevel1Tint` - The tint color of the AirSense icon when the AirSenseStatus is WARNING_LEVEL_1.
* `uxsdk_airSenseIconWarningLevel2Tint` - The tint color of the AirSense icon when the AirSenseStatus is WARNING_LEVEL_2.
* `uxsdk_airSenseIconWarningLevel3Tint` - The tint color of the AirSense icon when the AirSenseStatus is WARNING_LEVEL_3.
* `uxsdk_airSenseIconWarningLevel4Tint` - The tint color of the AirSense icon when the AirSenseStatus is WARNING_LEVEL_4.
* `uxsdk_linkTextSize` - The text size of the link to the terms and conditions dialog.
* `uxsdk_linkTextColor` - The text color of the link to the terms and conditions dialog.
* `uxsdk_linkTextBackground` - The background of the link to the terms and conditions dialog.
* `uxsdk_linkTextAppearance` - The text appearance of the link to the terms and conditions dialog.
* `uxsdk_checkBoxTextSize` - The text size of the checkbox that indicates a user's preference to never show the dialog again.
* `uxsdk_checkBoxTextColor` - The text color of the checkbox that indicates a user's preference to never show the dialog again.
* `uxsdk_checkBoxTextBackground` - The background of the checkbox that indicates a user's preference to never show the dialog again.
* `uxsdk_checkBoxTextAppearance` - The text appearance of the checkbox that indicates a user's preference to never show the dialog again.
* `uxsdk_warningDialogTheme` - The theme of the warning dialog.
* `uxsdk_termsDialogTheme` - The theme of the terms and conditions dialog.
</details>

### Java Example
```java
AirSenseWidget airSenseWidget = findViewById(R.id.widget_air_sense);
airSenseWidget.setAirSenseConnectedStateIcon(getResources().getDrawable(R.drawable.ic_airplanemode_active_white_24dp));
airSenseWidget.setAirSenseDisconnectedStateIcon(getResources().getDrawable(R.drawable.ic_airplanemode_inactive_white_24dp));
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.DISCONNECTED, getResources().getColor(R.color.red));
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.NO_AIRPLANES_NEARBY, getResources().getColor(R.color.orange));
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_0, getResources().getColor(R.color.yellow));
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_1, getResources().getColor(R.color.green));
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_2, getResources().getColor(R.color.blue));
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_3, getResources().getColor(R.color.purple));
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_4, getResources().getColor(R.color.pink));
airSenseWidget.setWarningDialogTheme(R.style.AirSenseTheme);
airSenseWidget.setCheckBoxTextColor(getResources().getColor(R.color.white));
airSenseWidget.setTermsLinkTextColor(getResources().getColor(R.color.pink));
```

### Kotlin Example
```kotlin
val airSenseWidget: AirSenseWidget = findViewById(R.id.widget_air_sense)
airSenseWidget.airSenseConnectedStateIcon = resources.getDrawable(R.drawable.ic_airplanemode_active_white_24dp))
airSenseWidget.airSenseDisconnectedStateIcon = resources.getDrawable(R.drawable.ic_airplanemode_inactive_white_24dp))
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.DISCONNECTED, resources.getColor(R.color.red))
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.NO_AIRPLANES_NEARBY, resources.getColor(R.color.orange))
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_0, resources.getColor(R.color.yellow))
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_1, resources.getColor(R.color.green))
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_2, resources.getColor(R.color.blue))
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_3, resources.getColor(R.color.purple))
airSenseWidget.setAirSenseIconTintColor(AirSenseWidgetModel.AirSenseStatus.WARNING_LEVEL_4, resources.getColor(R.color.pink))
airSenseWidget.warningDialogTheme = R.style.AirSenseTheme
airSenseWidget.checkBoxTextColor = resources.getColor(R.color.white)
airSenseWidget.termsLinkTextColor = resources.getColor(R.color.pink)
```

The checkbox and button colors of the warning dialog can be customized using a custom theme. Use colorAccent to customize the color of the "OK" button and the checked checkbox, and use android:textColorSecondary to customize the color of the unchecked checkbox.
#### styles.xml
```xml
<style name="AirSenseTheme" parent="Theme.AppCompat.Dialog.Alert">
    <item name="colorAccent">@color/pink</item>
    <item name="android:textColorSecondary">@color/white</item>
</style>
```

[[/images/widgets/airsense/warning-dialog-custom.png|Customized AirSense Warning Dialog|width=250px]]

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `var airSenseConnectedStateIcon: Drawable?` - The icon that is displayed when a product is connected.
* `fun setAirSenseConnectedStateIcon(@DrawableRes resourceId: Int)` - Set the icon that is displayed when a product is connected.
* `var airSenseDisconnectedStateIcon: Drawable?` - The icon that is displayed when no product is connected.
* `fun setAirSenseDisconnectedStateIcon(@DrawableRes resourceId: Int)` - Set the icon that is displayed when no product is connected.
* `var airSenseIconBackground: Drawable?` - The background of the AirSense icon.
* `fun setAirSenseIconBackground(@DrawableRes resourceId: Int)` - Set the background of the AirSense icon.
* `fun setAirSenseIconTintColor(status: AirSenseWidgetModel.AirSenseStatus, @ColorInt color: Int)` - Set the tint color of the AirSenseIcon when the AirSenseStatus is the given value.
* `fun getAirSenseIconTintColor(status: AirSenseWidgetModel.AirSenseStatus): Int` - Get the tint color of the AirSenseIcon when the AirSenseStatus is the given value.
* `var warningDialogTheme: Int` - The theme of the warning dialog.
* `var termsDialogTheme: Int` - The theme of the terms and conditions dialog.
* `var termsLinkTextAppearance: Int` - The text appearance of the link to the terms and conditions dialog.
* `var termsLinkTextColor: Int` - The text color of the link to the terms and conditions dialog.
* `var termsLinkTextBackground: Drawable?` - The background of the link to the terms and conditions dialog.
* `fun setTermsLinkTextBackground(@DrawableRes resourceId: Int)` - Set the background of the link to the terms and conditions dialog.
* `var termsLinkTextSize: Float` - The text size of the link to the terms and conditions dialog.
* `var checkBoxTextAppearance: Int` - The text appearance of the checkbox that indicates a user's preference to never show the dialog again.
* `var checkBoxTextColor: ColorStateList?` - The text color of the checkbox that indicates a user's preference to never show the dialog again.
* `fun setCheckBoxTextColor(@ColorInt color: Int)` - Set the text color of the checkbox that indicates a user's preference to never show the dialog again.
* `var checkBoxTextBackground: Drawable?` - The background of the checkbox that indicates a user's preference to never show the dialog again.
* `fun setCheckBoxBackground(@DrawableRes resourceId: Int)` - Set the background of the checkbox that indicates a user's preference to never show the dialog again.
* `var checkBoxTextSize: Float` - The text size of the checkbox that indicates a user's preference to never show the dialog again.
</details>

### Hooks
The widget provides hooks for users to add functionality based on state changes in the widget. The AirSense widget provides the following hooks
1. `AirSenseWidgetState` - Provides hooks in events received by the widget from the widget model.
  * `data class ProductConnected(val isConnected: Boolean) : AirSenseWidgetState()` - Event when product is connected or disconnected.
  * `data class AirSenseConnected(val isConnected: Boolean) : AirSenseWidgetState()` - Event when the AirSense system is connected.
  * `data class AirSenseWarningLevelUpdate(val airSenseWarningLevel: AirSenseWarningLevel) : AirSenseWidgetState()` - Event when the AirSense warning level is updated.
  * `data class AirSenseStatusUpdate(val airSenseStatus: AirSenseWidgetModel.AirSenseStatus) : AirSenseWidgetState()` - Event when the AirSense status is updated.

The user can subscribe to this using `fun getWidgetStateUpdate(): Flowable<AirSenseWidgetState>`

2. `AirSenseWidgetUIState` - Provides hooks in events related to user interaction with the widget. 
  * `object WarningDialogDismiss : AirSenseWidgetUIState()` - Event when the warning dialog is dismissed.
  * `object TermsLinkTap : AirSenseWidgetUIState()` - Event when the link to the terms and conditions dialog is tapped.
  * `object TermsDialogDismiss : AirSenseWidgetUIState()` - Event when the terms and conditions dialog is dismissed.
  * `data class DontShowAgainCheckBoxTap(val isChecked: Boolean) : AirSenseWidgetUIState()` - Event when the "Don't show again" checkbox is tapped.

The user can subscribe to this using `fun getUIStateUpdates(): Flowable<AirSenseWidgetUIState>`