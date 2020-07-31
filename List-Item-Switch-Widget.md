The widget is an extension of the [[List Item Title Widget| List-Item-Base-Widgets#List-Item-Title-Widget]]. The primary purpose of this widget is to represent binary states and provide the user an option to toggle between them. 

```kotlin
abstract class ListItemSwitchWidget<T> @JvmOverloads constructor(
        context: Context,
        attrs: AttributeSet? = null,
        defStyleAttr: Int = 0
) : ListItemTitleWidget<T>(context, attrs, defStyleAttr)
```

<kbd>[[/images/listitemwidgets/basewidgets/list_item_switch.png|BaseWidgets|width=800px]]</kbd>

The widget provides API to toggle the presentation of the switch.

1. `protected fun setChecked(isSwitchChecked: Boolean)` 
This function can be used to change the state of the widget.

Example of the widget is [[Novice Mode List Item Widget | Novice-Mode-List-Item-Widget]].

The UI elements can be customized to match the style of the user's application. The customizations can be done using attributes in XML or programmatically using the APIs.

#### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_list_item_switch_thumb_icon` - The icon for the switch thumb.
* `uxsdk_list_item_switch_track_icon` - The icon for the switch track.
* `uxsdk_list_item_switch_background` - The background for the switch.

</details>

#### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `var switchThumbIcon: Drawable?` - The icon for the switch thumb.
* `var switchTrackIcon: Drawable?` - The icon for the switch track.
* `var switchBackground: Drawable?` - The background for the switch.


</details>

#### Recommended selector for switch track icon 
```xml
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_enabled="false" android:drawable="@drawable/track_gray_border" />
    <item android:state_enabled="true" android:state_checked="true" android:drawable="@drawable/track_solid_green" />
    <item android:state_enabled="true" android:drawable="@drawable/track_white_border" />
</selector>
```

#### Recommended selector for switch thumb icon
```xml
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_enabled="false" android:drawable="@drawable/thumb_icon_disabled" />
    <item android:drawable="@drawable/thumb_icon_enabled" />
</selector>
```