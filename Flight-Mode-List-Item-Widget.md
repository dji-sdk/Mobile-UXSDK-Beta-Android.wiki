Flight Mode List Item Widget is a [[LABEL|List-Item-Label-Button-Widget#label]] type of widget which will display the current [FlightMode](https://developer.dji.com/api-reference/android-api/Components/FlightController/DJIFlightController_DJIFlightControllerCurrentState.html?search=flightmode&i=0&#djiflightcontroller_djiflightcontrollerflightmode_inline). 
Following are examples of the widget states:

**Disconnected**

<kbd>[[/images/listitemwidgets/flightmode/disconnected.png|SDCardStatusListItemWidget|width=350px]]</kbd>

**Sport**

<kbd>[[/images/listitemwidgets/flightmode/sport.png|SDCardStatusListItemWidget|width=350px]]</kbd> 

**Tripod**

<kbd>[[/images/listitemwidgets/flightmode/tripod.png|SDCardStatusListItemWidget|width=350px]]</kbd> 

**P-Atti**

<kbd>[[/images/listitemwidgets/flightmode/p-atti.png|SDCardStatusListItemWidget|width=350px]]</kbd> 


## Usage
```xml
<dji.ux.beta.core.listitemwidget.flightmode.FlightModeListItemWidget
     android:id="@+id/flight_mode_list_item"
     android:layout_width="match_parent"
     android:layout_height="wrap_content"/>
```


## Customizations

The UI elements can be customized to match the style of the user's application. The customizations can be done using attributes in XML or programmatically using the APIs. The widget supports all the customizations that its parent [[LABEL|List-Item-Label-Button-Widget#label]] widget supports.

### XML Example
```xml
<dji.ux.beta.core.listitemwidget.flightmode.FlightModeListItemWidget
   android:id="@+id/flight_mode_list_item"
   android:layout_width="match_parent"
   android:background="@color/uxsdk_gray_58"
   app:uxsdk_list_item_title_text_color="@color/black"
   app:uxsdk_list_item_normal_color="@color/green"
   app:uxsdk_list_item_disconnected_color="@color/uxsdk_red"
   android:layout_height="wrap_content"/>
```

<kbd>[[/images/listitemwidgets/flightmode/custom_disconnected.png|SDCardStatusListItemWidget|width=350px]]</kbd> 

<kbd>[[/images/listitemwidgets/flightmode/custom_sport.png|SDCardStatusListItemWidget|width=350px]]</kbd> 

<kbd>[[/images/listitemwidgets/flightmode/custom_tripod.png|SDCardStatusListItemWidget|width=350px]]</kbd> 

### Java Example 
```java
FlightModeListItemWidget flightModeListItemWidget = findViewById(R.id.flight_mode_list_item);
flightModeListItemWidget.setListItemTitleTextColor(getResources().getColor(R.color.black));
flightModeListItemWidget.setBackgroundColor(getResources().getColor(R.color.uxsdk_gray_58));
flightModeListItemWidget.setNormalValueColor(getResources().getColor(R.color.uxsdk_green));
flightModeListItemWidget.setDisconnectedValueColor(getResources().getColor(R.color.uxsdk_red));
```
### Kotlin Example
```kotlin
val flightModeListItemWidget = FlightModeListItemWidget(context)
flightModeListItemWidget.listItemTitleTextColor = resources.getColor(R.color.black)
flightModeListItemWidget.setBackgroundColor(resources.getColor(R.color.uxsdk_gray_58))
flightModeListItemWidget.normalValueColor = resources.getColor(R.color.uxsdk_green)
flightModeListItemWidget.disconnectedValueColor = resources.getColor(R.color.uxsdk_red)
```

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget. 
The FlightModeListItemStateWidget provides the following hooks
1. `FlightModeListItemState` - Provides hooks in events received by the widget from the widget model.
   * `data class ProductConnected(val isConnected: Boolean) : FlightModeListItemState()` - Event when the product is connected or disconnected.
   * `data class FlightModeTextUpdated(val flightModeText: String) : FlightModeListItemState()` - Event when the flight mode is updated.

The user can subscribe to this using `public override fun getWidgetStateUpdate(): Flowable<FlightModeListItemState>`
