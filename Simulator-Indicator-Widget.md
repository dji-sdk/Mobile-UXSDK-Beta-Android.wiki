Simulator Indicator Widget will display the current state of the simulator. 
Simulator Indicator Widget has two states
 * <kbd>[[/images/widgets/simulator/simulator-indicator/ic_siumulator_active.png|SimulatorIndicatorWidget|width=50px]]</kbd> **Active** - Green icon indicates simulator is currently running on the device
 * <kbd>[[/images/widgets/simulator/simulator-indicator/ic_simulator_inactive.png|SimulatorIndicatorWidget|width=50px]]</kbd> **Inactive** - White icon indicates simulator is currently turned off on the device

## Usage
```xml
<dji.ux.beta.widget.simulator.SimulatorIndicatorWidget
   android:id="@+id/widget_simulator_indicator"
   android:layout_width="50dp"
   android:layout_height="50dp" />
```

## Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example
```xml
<dji.ux.beta.widget.simulator.SimulatorIndicatorWidget
        android:id="@+id/widget_simulator_indicator"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:padding="@dimen/topbar_padding"
        app:uxsdk_simulatorActiveDrawable="@drawable/ic_sim_on"
        app:uxsdk_simulatorInactiveDrawable="@drawable/ic_sim_off"/>
```

### Java Example 
```java
SimulatorIndicatorWidget simulatorIndicatorWidget = findViewById(R.id.widget_simulator_indicator);
simulatorIndicatorWidget.setSimulatorInactiveDrawable(getResources().getDrawable(R.drawable.ic_sim_off));
simulatorIndicatorWidget.setSimulatorActiveDrawable(getResources().getDrawable(R.drawable.ic_sim_on));
```
<kbd>[[/images/widgets/simulator/simulator-indicator/ic_simulator_active_custom.png|SimulatorIndicatorWidget|width=50px]]</kbd>

<kbd>[[/images/widgets/simulator/simulator-indicator/ic_simulator_inactive_custom.png|SimulatorIndicatorWidget|width=50px]]</kbd>
### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_simulatorActiveDrawable` - The drawable used when simulator is running
* `uxsdk_simulatorInactiveDrawable` - The drawable used when simulator is not running
* `uxsdk_iconBackground` - The drawable used for the background of the widget icon
* `uxsdk_onStateChange` - The id of the [Simulator Control Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Simulator-Control-Widget) that should react when this widget is tapped.
</details>

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `void setSimulatorActiveDrawable(@DrawableRes int resourceId)` - Set the icon resource for simulator in active state.
* `void setSimulatorActiveDrawable(@Nullable Drawable drawable)` - Set the icon drawable for simulator in active state.
* `@Nullable  Drawable getSimulatorActiveDrawable()` - Get the icon representing the simulator in active state.
* `void setSimulatorInactiveDrawable(@DrawableRes int resourceId)` - Set the icon resource for simulator in inactive state.
* `void setSimulatorInactiveDrawable(@Nullable Drawable drawable)` - Set the icon drawable for simulator in inactive state.
* `@Nullable Drawable getSimulatorInactiveDrawable()` - Get the icon representing the simulator in inactive state.
* `void setIconBackground(@DrawableRes int resourceId)` - Set the background of the simulator state icon.
* `void setIconBackground(@Nullable Drawable drawable)` - Set the background of the simulator state icon.
* `@Nullable Drawable getIconBackground()` - Get the background of the simulator state icon.
* `void setStateChangeCallback(OnStateChangeCallback<Object> stateChangeCallback)` - The interface to react to the tapping of the widget.

</details>