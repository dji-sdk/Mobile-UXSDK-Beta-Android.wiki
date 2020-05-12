SD Card Status List Item Widget is a [[LABEL_BUTTON|List-Item-Label-Button-Widget#LABEL_BUTTON]] type of widget which will display the remaining capacity of the SD card and [SDCardOperationState](https://developer.dji.com/api-reference/android-api/Components/Camera/DJICamera.html?search=operation&i=0&#djicamera_djicamerasdcardoperationstate_inline). 

Following are examples of the widget states:

**Disconnected**

<kbd>[[/images/listitemwidgets/sdcardstatus/disconnected.png\|SDCardStatusListItemWidget\|width=400px]]</kbd>

**CurrentSDCardState: Normal**

<kbd>[[/images/listitemwidgets/sdcardstatus/normal.png\|SDCardStatusListItemWidget\|width=400px]]</kbd>

**CurrentSDCardState: Slow**

<kbd>[[/images/listitemwidgets/sdcardstatus/slow.png\|SDCardStatusListItemWidget\|width=400px]]</kbd>

**CurrentSDCardState: Not Inserted**

<kbd>[[/images/listitemwidgets/sdcardstatus/not_inserted.png\|SDCardStatusListItemWidget\|width=400px]]</kbd>

It also provides an option to format the SD card. Tapping on the format button will show the format confirmation dialogs.

**Format confirmation dialog**

<kbd>[[/images/listitemwidgets/sdcardstatus/format_confirm.png\|SDCardStatusListItemWidget\|width=300px]]</kbd> 

**Format success dialog**

<kbd>[[/images/listitemwidgets/sdcardstatus/format_success.png\|SDCardStatusListItemWidget\|width=300px]]</kbd> 

**Format error dialog**

<kbd>[[/images/listitemwidgets/sdcardstatus/format_error.png\|SDCardStatusListItemWidget\|width=300px]]</kbd> 


## Usage
```xml
<dji.ux.beta.core.listitemwidget.sdcardstatus.SDCardStatusListItemWidget
   android:id="@+id/sd_card_status_list_item"
   android:layout_width="match_parent"
   android:layout_height="wrap_content"/>
```


## Customizations

The UI elements can be customized to match the style of the user's application. The customizations can be done using attributes in XML or programmatically using the APIs. The widget supports all the customizations that its parent [[LABEL_BUTTON|List-Item-Label-Button-Widget#LABEL_BUTTON]] supports.

### XML Example
```xml
<dji.ux.beta.core.listitemwidget.sdcardstatus.SDCardStatusListItemWidget
   android:id="@+id/sd_card_status_list_item"
   android:layout_width="match_parent"
   android:background="@color/uxsdk_gray_58"
   app:uxsdk_list_item_button_text_color="@color/uxsdk_red"
   app:uxsdk_list_item_warning_color="@color/uxsdk_yellow"
   app:uxsdk_list_item_normal_color="@color/uxsdk_green_material_800"
   app:uxsdk_list_item_title_text_color="@color/black"
   android:layout_height="wrap_content"/>
```

<kbd>[[/images/listitemwidgets/sdcardstatus/custom_normal.png|SDCardStatusListItemWidget|width=350px]]</kbd>

<kbd>[[/images/listitemwidgets/sdcardstatus/custom_slow.png|SDCardStatusListItemWidget|width=350px]]</kbd>

The dialogs can be customized by using a custom theme.

```xml
<style name="UXSDKDialogCustomTheme" parent="Theme.AppCompat.Dialog.Alert">
   <item name="colorAccent">@color/uxsdk_red</item>
   <item name="android:background">@color/uxsdk_gray_58</item>
</style>
```

<kbd>[[/images/listitemwidgets/sdcardstatus/custom_format_confirm.png|SDCardStatusListItemWidget|width=250px]]</kbd>

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_list_item_dialog_theme` - The style resource for theming the dialogs.
* `uxsdk_format_confirmation_dialog_icon` - The drawable used for the format confirmation dialog.
* `uxsdk_format_success_dialog_icon` - The drawable used for the format success dialog.
* `uxsdk_format_error_dialog_icon` - The drawable used for the format error dialog.
</details>

### Java Example 
```java
SDCardStatusListItemWidget sdCardItem = findViewById(R.id.widget_sd_card_status_list_item);
sdCardItem.setBackgroundColor(getResources().getColor(R.color.uxsdk_gray_58));
sdCardItem.setListItemTitleTextColor(getResources().getColor(R.color.uxsdk_black));
sdCardItem.setListItemButtonTextColor(getResources().getColor(R.color.uxsdk_red));
sdCardItem.setWarningValueColor(getResources().getColor(R.color.uxsdk_yellow));
sdCardItem.setNormalValueColor(getResources().getColor(R.color.uxsdk_green_material_800));
```
### Kotlin Example
```kotlin
val sdCardItem: SDCardStatusListItemWidget = SDCardStatusListItemWidget(context)
sdCardItem.setBackgroundColor(resources.getColor(R.color.uxsdk_gray_58))
sdCardItem.listItemTitleTextColor = resources.getColor(R.color.uxsdk_black)
sdCardItem.listItemButtonTextColor = resources.getColor(R.color.uxsdk_red)
sdCardItem.warningValueColor = resources.getColor(R.color.uxsdk_yellow)
sdCardItem.normalValueColor = resources.getColor(R.color.uxsdk_green_material_800)
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `@StyleRes var dialogTheme: Int` - The style resource for all the format dialogs.
* `var formatConfirmationDialogIcon: Drawable?` - The drawable used for the format confirmation dialog.
* `var formatSuccessDialogIcon: Drawable?` - The drawable used for the format success dialog.
* `var formatErrorDialogIcon: Drawable?` - The drawable used for the format error dialog.

</details>

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget. 
The SDCardStatusListItemWidget provides the following hooks
1. `SDCardListItemState` - Provides hooks in events received by the widget from the widget model.
   * `data class ProductConnected(val isConnected: Boolean) : SDCardListItemState()` - Event when the product is connected or disconnected.
   * `data class CurrentSDCardListItemState(val sdCardState: SDCardStatusListItemWidgetModel.SDCardState) : SDCardListItemState()` - Event when the SD card state is updated. The SD card state provides the current [SDCardOperationState](https://developer.dji.com/api-reference/android-api/Components/Camera/DJICamera.html?search=operation&i=0&#djicamera_djicamerasdcardoperationstate_inline) and the remaining SD card capacity.

The user can subscribe to this using `public override fun getWidgetStateUpdate(): Flowable<SDCardListItemState>`

2. `WidgetUIState` - Provides hooks in events related to user interaction with the widget.
   * `object ButtonClick : WidgetUIState()` - Event when the button is clicked.
   * `data class DialogDisplayed(val info: Any?)` - Event when a dialog is displayed.
   * `data class DialogActionConfirm(val info: Any?)` - Event when the positive button on the dialog is clicked.
   * `data class DialogActionDismiss(val info: Any?)` - Event when a dialog is dismissed.

The info param is an instance of SDCardListItemDialogState and can be used as a dialog identifier. Its types are
   * `FormatConfirmationDialog` - Dialog shown for confirming format action.
   * `FormatSuccessDialog` - Dialog shown when format action is successful.
   * `FormatErrorDialog` - Dialog shown when format action fails.

The user can subscribe to this using `fun getUIStateUpdates(): Flowable<WidgetUIState>`
