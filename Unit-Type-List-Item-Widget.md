Unit Type List Item Widget is a [[RADIO_BUTTON | List-Item-Radio-Button-Widget]] type of widget which displays the Unit System used. The currently enabled unit type will be highlighted. The widget provides functionality to change the unit type by tapping on any option. Changing the unit type will change the unit system used in all the widgets. For example, [[Max Altitude List Item Widget | Max-Altitude-List-Item-Widget]], [[Max Flight Distance List Item Widget | Max-Flight-Distance-List-Item-Widget]].

Following are examples of the widget states:

**Disconnected**

<kbd>[[/images/listitemwidgets/unittype/disconnected.png\|unittypeListItemWidget\|width=350px]]</kbd> 


**Imperial**

<kbd>[[/images/listitemwidgets/unittype/imperial.png\|unittypeListItemWidget\|width=350px]]</kbd> 


**Metric**

<kbd>[[/images/listitemwidgets/unittype/metric.png\|unittypeListItemWidget\|width=350px]]</kbd> 


## Usage
```xml
<dji.ux.beta.core.listitemwidget.unittype.UnitTypeListItemWidget
     android:id="@+id/unit_type_list_item"
     android:layout_width="match_parent"
     android:layout_height="wrap_content" />
```


## Customizations

The UI elements can be customized to match the style of the user's application. The customizations can be done using attributes in XML or programmatically using the APIs. The widget supports all the customizations that its parent [[RADIO_BUTTON | List-Item-Radio-Button-Widget]] widget supports.

### XML Example
```xml
<dji.ux.beta.core.listitemwidget.unittype.UnitTypeListItemWidget
     android:id="@+id/unit_type_list_item2"
     android:layout_width="match_parent"
     android:layout_height="wrap_content"
     android:background="@color/white"
     app:uxsdk_center_option_background_selector="@drawable/selector_radio_button"
     app:uxsdk_first_option_background_selector="@drawable/selector_radio_button"
     app:uxsdk_last_option_background_selector="@drawable/selector_radio_button"
     app:uxsdk_list_item_icon_color="@color/black"
     app:uxsdk_list_item_title_text_color="@color/black"
     app:uxsdk_option_color_state_list="@color/radio_button_colors" />
```

#### Example of selectors
<details> 
<summary markdown="span">Single Background Selector</summary>

```xml
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_enabled="false" >
        <shape android:shape="rectangle">
            <stroke android:width="0.5dp" android:color="@color/gray_45" />
        </shape>
    </item>
    <item android:state_checked="true">
        <shape android:shape="rectangle">
            <solid android:color="@color/blue" />
            <stroke android:width="1dp" android:color="@color/blue" />
        </shape>
    </item>
    <item android:state_checked="false">
        <shape android:shape="rectangle">
            <stroke android:width="1dp" android:color="@color/blue" />
        </shape>
    </item>
</selector>
```

</details>

<kbd>[[/images/listitemwidgets/unittype/custom_disconnected.png|unittypeListItemWidget|width=350px]]</kbd>

<kbd>[[/images/listitemwidgets/unittype/custom_imperial.png|unittypeListItemWidget|width=350px]]</kbd> 

<kbd>[[/images/listitemwidgets/unittype/custom_metric.png|unittypeListItemWidget|width=350px]]</kbd>

<details>

<summary markdown="span">Text color selectors</summary>

```xml
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:color="@color/gray_45" android:state_enabled="false" />
    <item android:color="@color/uxsdk_black" android:state_checked="true" />
    <item android:color="@color/uxsdk_black" android:state_checked="false" />
</selector>
```

</details>


### Java Example 
```java
UnitTypeListItemWidget unitTypeListItemWidget = findViewById(R.id.unit_type_list_item);
unitTypeListItemWidget.setCenterOptionBackgroundSelector(getResources().getDrawable(R.drawable.selector_radio_button));
unitTypeListItemWidget.setFirstOptionBackgroundSelector(getResources().getDrawable(R.drawable.selector_radio_button));
unitTypeListItemWidget.setLastOptionBackgroundSelector(getResources().getDrawable(R.drawable.selector_radio_button));
unitTypeListItemWidget.setOptionColorStateList(getResources().getColorStateList((R.color.radio_button_colors)));
unitTypeListItemWidget.setBackgroundColor(getResources().getColor(R.color.white));
unitTypeListItemWidget.setListItemTitleIconColor(getResources().getColor(R.color.black));
unitTypeListItemWidget.setListItemTitleTextColor(getResources().getColor(R.color.black));
```
### Kotlin Example
```kotlin
val unitTypeListItemWidget = findViewById<UnitTypeListItemWidget>(R.id.unit_type_list_item)
unitTypeListItemWidget.centerOptionBackgroundSelector = resources.getDrawable(R.drawable.selector_radio_button)
unitTypeListItemWidget.firstOptionBackgroundSelector = resources.getDrawable(R.drawable.selector_radio_button)
unitTypeListItemWidget.lastOptionBackgroundSelector = resources.getDrawable(R.drawable.selector_radio_button)
unitTypeListItemWidget.optionColorStateList = resources.getColorStateList(R.color.radio_button_colors)
unitTypeListItemWidget.setBackgroundColor(resources.getColor(R.color.white))
unitTypeListItemWidget.listItemTitleIconColor = resources.getColor(R.color.black)
unitTypeListItemWidget.listItemTitleTextColor = resources.getColor(R.color.black)
```

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget. 
The UnitTypeListItemWidget provides the following hooks:
1. `UnitTypeListItemState` - Provides hooks in events received by the widget from the widget model.
   * `data class ProductConnected(val isConnected: Boolean) : UnitTypeListItemState()` - Event when the product is connected or disconnected.
   * `object SetUnitTypeSuccess : UnitTypeListItemState()` - Event when the unit type is set successfully.
   * `data class SetUnitTypeFailed(val error: UXSDKError) : UnitTypeListItemState()` - Event when setting the unit type fails.
   * `data class UnitTypeUpdated(val unitTypeState: UnitTypeState) : UnitTypeListItemState()` - Event when the unit type is updated.

The user can subscribe to this using `public override fun getWidgetStateUpdate(): Flowable<UnitTypeListItemState>`

2. `WidgetUIState` - Provides hooks in events related to user interaction with the widget.
   * `data class OptionTapped(val optionIndex: Int, val optionLabel: String) : WidgetUIState()` - Event when an option is clicked.

The user can subscribe to this using `fun getUIStateUpdates(): Flowable<WidgetUIState>`
