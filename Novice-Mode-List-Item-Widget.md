Novice Mode List Item Widget is a [[SWITCH|List-Item-Switch-Widget]] type of widget. It provides a button to toggle the drone in and out of `Novice Mode` also known as `Beginner Mode`. Novice Mode limits the flight's height limit and flight's distance limit. It can be used by new drone pilots to practice flying a drone.

Following are examples of the widget states:

**Disconnected**

<kbd>[[/images/listitemwidgets/novicemode/disconnected.png\|novicemodeListItemWidget\|width=450px]]</kbd>

**Disabled**

<kbd>[[/images/listitemwidgets/novicemode/disabled.png\|novicemodeListItemWidget\|width=450px]]</kbd>

**Enabled**

<kbd>[[/images/listitemwidgets/novicemode/enabled.png\|novicemodeListItemWidget\|width=450px]]</kbd>

The user will be shown an alert dialog when Novice Mode is enabled.

<kbd>[[/images/listitemwidgets/novicemode/success_dialog.png|novicemodeListItemWidget|width=350px]]</kbd>

The user will be shown a warning confirmation dialog while switching out of Novice Mode.

<kbd>[[/images/listitemwidgets/novicemode/confirmation_dialog.png|novicemodeListItemWidget|width=350px]]</kbd>

## Usage
```xml
<dji.ux.beta.core.listitemwidget.novicemode.NoviceModeListItemWidget
     android:id="@+id/novice_mode_list_item"
     android:layout_width="match_parent"
     android:layout_height="wrap_content" />
```


## Customizations

The UI elements can be customized to match the style of the user's application. The customizations can be done using attributes in XML or programmatically using the APIs. The widget supports all the customizations that its parent [[SWITCH|List-Item-Switch-Widget]] supports.

### XML Example
```xml
<dji.ux.beta.core.listitemwidget.novicemode.NoviceModeListItemWidget
     android:id="@+id/novice_mode_list_item"
     android:background="@color/uxsdk_white"
     app:uxsdk_list_item_icon_color="@color/black"
     app:uxsdk_list_item_title_text_color="@color/black"
     app:uxsdk_list_item_dialog_theme="@style/UXSDKDialogCustomTheme"
     app:uxsdk_list_item_switch_background="@drawable/custom_background"
     android:layout_width="match_parent"
     android:layout_height="wrap_content" />
```

<kbd>[[/images/listitemwidgets/novicemode/custom_disconnected.png|novicemodeListItemWidget|width=350px]]</kbd>

<kbd>[[/images/listitemwidgets/novicemode/custom_disabled.png|novicemodeListItemWidget|width=350px]]</kbd>

<kbd>[[/images/listitemwidgets/novicemode/custom_enabled.png|novicemodeListItemWidget|width=350px]]</kbd>


The switch can be customized by using a state drawable.

```xml
<selector xmlns:android="http://schemas.android.com/apk/res/android">
     <item android:state_enabled="false" android:drawable="@drawable/black_border_background" />
     <item android:state_enabled="true" android:state_checked="true" android:drawable="@drawable/red_background" />
     <item android:state_enabled="true" android:drawable="@drawable/black_border_background" />
</selector>
```

The dialogs can be customized by using a custom theme.

```xml
<style name="UXSDKDialogCustomTheme" parent="Theme.AppCompat.Dialog.Alert">
     <item name="colorAccent">@color/uxsdk_red</item>
     <item name="android:background">@color/uxsdk_white</item>
     <item name="android:textColorPrimary">@color/uxsdk_black</item>
     <item name="android:textColorSecondary">@color/uxsdk_black</item>
</style>
```

<kbd>[[/images/listitemwidgets/novicemode/custom_success_dialog.png|novicemodeListItemWidget|width=350px]]</kbd>

<kbd>[[/images/listitemwidgets/novicemode/custom_confirmation_dialog.png|novicemodeListItemWidget|width=350px]]</kbd>

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_list_item_dialog_theme` - The style resource for theming the dialogs.
* `uxsdk_list_item_confirmation_dialog_icon` - The icon for dialog shown when disabling novice mode.
* `uxsdk_list_item_success_dialog_icon` - The icon for dialog shown when novice mode is enabled.

</details>

### Java Example 
```java
NoviceModeListItemWidget noviceModeListItemWidget = new NoviceModeListItemWidget(this);
noviceModeListItemWidget.setDialogTheme(R.style.DialogTheme);
noviceModeListItemWidget.setListItemTitleIconColor(getResources().getColor(R.color.black));
noviceModeListItemWidget.setListItemTitleTextColor(getResources().getColor(R.color.black));
noviceModeListItemWidget.setBackgroundColor(getResources().getColor(R.color.white));
noviceModeListItemWidget.setSwitchTrackIcon(getResources().getDrawable(R.drawable.custom_drawable));
```

### Kotlin Example
```kotlin
val noviceModeListItemWidget = NoviceModeListItemWidget(this)
noviceModeListItemWidget.dialogTheme = R.style.DialogTheme
noviceModeListItemWidget.listItemTitleIconColor = resources.getColor(R.color.black)
noviceModeListItemWidget.listItemTitleTextColor = resources.getColor(R.color.black)
noviceModeListItemWidget.setBackgroundColor(resources.getColor(R.color.white))
noviceModeListItemWidget.switchTrackIcon = resources.getDrawable(R.drawable.custom_drawable)
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `@StyleRes var dialogTheme: Int` - The style resource for all the dialogs.
* `var confirmationDialogIcon: Drawable?` - The icon for dialog shown when disabling novice mode.
* `var successDialogIcon: Drawable?` - The icon for dialog shown when novice mode is enabled.

</details>

### Hooks
The widget provides hooks for the users to add functionality based on the state changes in the widget. 
The NoviceModeListItemWidget provides the following hooks
1. `NoviceModeListItemState` - Provides hooks in events received by the widget from the widget model.
   * `data class ProductConnected(val isConnected: Boolean) : NoviceModeListItemState()` - Event when the product is connected or disconnected.
   * `data class CurrentNoviceModeListItemState(val noviceModeState: NoviceModeState) : NoviceModeListItemState()` - Event when the novice mode state is updated.


The user can subscribe to this using `public override fun getWidgetStateUpdate(): Flowable<NoviceModeListItemState>`

2. `WidgetUIState` - Provides hooks in events related to user interaction with the widget.
   * `object ListItemClick : WidgetUIState()` - Event when list item is clicked.
   * `object SwitchToggle : WidgetUIState()` - Event when the switch is toggled.
   * `data class DialogDisplayed(val info: Any?)` - Event when a dialog is displayed.
   * `data class DialogActionConfirm(val info: Any?)` - Event when the positive button on the dialog is clicked.
   * `data class DialogActionDismiss(val info: Any?)` - Event when a dialog is dismissed.

The info param is an instance of NoviceModeItemDialogState and can be used as a dialog identifier. Its types are
   * `NoviceModeEnableSuccess` - Dialog shown when novice mode is enabled successfully.
   * `NoviceModeDisableConfirmation` - Dialog shown advising user while disabling novice mode.


The user can subscribe to this using `fun getUIStateUpdates(): Flowable<WidgetUIState>`