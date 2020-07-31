Overview List Item Widget is a [[LABEL|List-Item-Label-Button-Widget#label]] type of widget which will display the overall status of the drone. The color of the text changes depending on the severity of the status.
Following are examples of the widget states:

**Disconnected**

<kbd>[[/images/listitemwidgets/overview/disconnected.png|OverviewListItemWidget|width=350px]]</kbd>

**Normal**

<kbd>[[/images/listitemwidgets/overview/normal.png|OverviewListItemWidget|width=350px]]</kbd> 

**Warning**

<kbd>[[/images/listitemwidgets/overview/warning.png|OverviewListItemWidget|width=350px]]</kbd> 

**Error**

<kbd>[[/images/listitemwidgets/overview/error.png|OverviewListItemWidget|width=350px]]</kbd> 


## Usage
```xml
<dji.ux.beta.core.listitemwidget.overviewstatus.OverviewListItemWidget
     android:layout_width="match_parent"
     android:layout_height="wrap_content"/>
```


## Customizations

The UI elements can be customized to match the style of the user's application. The customizations can be done using attributes in XML or programmatically using the APIs. The widget supports all the customizations that its parent [[LABEL|List-Item-Label-Button-Widget#label]] widget supports.

### XML Example
```xml
<dji.ux.beta.core.listitemwidget.overviewstatus.OverviewListItemWidget
     android:layout_width="match_parent"
     android:layout_height="wrap_content"
     android:background="@color/white"
     app:uxsdk_list_item_title_text_color="@color/black"
     app:uxsdk_list_item_icon_color="@color/black"
     app:uxsdk_list_item_disconnected_color="@color/dark_gray"
     app:uxsdk_list_item_normal_color="@color/blue" />
```

<kbd>[[/images/listitemwidgets/overview/custom_disconnected.png|OverviewListItemWidget|width=350px]]</kbd> 

<kbd>[[/images/listitemwidgets/overview/custom_normal.png|OverviewListItemWidget|width=350px]]</kbd> 

<kbd>[[/images/listitemwidgets/overview/custom_warning.png|OverviewListItemWidget|width=350px]]</kbd> 

<kbd>[[/images/listitemwidgets/overview/custom_error.png|OverviewListItemWidget|width=350px]]</kbd> 

### Java Example 
```java
OverviewListItemWidget overviewListItemWidget = new OverviewListItemWidget(this);
overviewListItemWidget.setBackgroundColor(getResources().getColor(R.color.white));
overviewListItemWidget.setListItemTitleIconColor(getResources().getColor(R.color.black));
overviewListItemWidget.setListItemTitleTextColor(getResources().getColor(R.color.black));
overviewListItemWidget.setDisconnectedValueColor(getResources().getColor(R.color.dark_gray));
overviewListItemWidget.setNormalValueColor(getResources().getColor(R.color.blue));
```
### Kotlin Example
```kotlin
val overviewListItemWidget = OverviewListItemWidget(this)
overviewListItemWidget.setBackgroundColor(resources.getColor(R.color.white))
overviewListItemWidget.listItemTitleIconColor = resources.getColor(R.color.black)
overviewListItemWidget.listItemTitleTextColor = resources.getColor(R.color.black)
overviewListItemWidget.disconnectedValueColor = resources.getColor(R.color.dark_gray)
overviewListItemWidget.normalValueColor = resources.getColor(R.color.blue)
```

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget. 
The OverviewListItemWidget provides the following hooks
1. `OverviewListItemState` - Provides hooks in events received by the widget from the widget model.
   * `data class ProductConnected(val isConnected: Boolean) : OverviewListItemState()` - Event when the product is connected or disconnected.
   * `data class CurrentOverviewStatus(val overviewState: OverviewState) : OverviewListItemState()` - Event when the status of the drone is updated.

The user can subscribe to this using `public override fun getWidgetStateUpdate(): Flowable<OverviewListItemState>`
