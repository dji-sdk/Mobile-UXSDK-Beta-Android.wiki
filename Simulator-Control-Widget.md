Widget can be used for quick simulation of the aircraft flight. Aircraft should be connected to run the simulation. User can enter the location coordinates, satellite count and data frequency. The user has the option to save presets to reuse simulation configuration.

[[/images/widgets/simulator/simulator-control/simulator_active.gif|SimulatorControlWidget|width=500px]]

### Simulation parameters
The following parameters are simulated
* Aircraft location coordinates
* Aircraft real world coordinates
* GPS satellites
* Data frequency
* Aircraft Status (Motors On, Is Aircraft Flying)
* Aircraft Attitude
* Wind speed in x, y and z directions (can be simulated once the simulator is running)

### Presets
User can store configurations to be used as presets.

<kbd>[[/images/widgets/simulator/simulator-control/save_preset.gif|SimulatorControlWidget|width=500px]]</kbd>  <kbd>[[/images/widgets/simulator/simulator-control/load_preset.gif|SimulatorControlWidget|width=500px]]</kbd>


## Usage
```xml
<dji.ux.beta.widget.simulator.SimulatorControlWidget
   android:id="@+id/widget_simulator"
   android:layout_width="300dp"
   android:layout_height="match_parent"/>
```

## Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example
```xml
<dji.ux.beta.widget.simulator.SimulatorControlWidget
        android:id="@+id/widget_simulator"
        android:layout_width="300dp"
        android:layout_height="match_parent"
        android:background="@color/white"
        app:uxsdk_valueTextColor="@color/red"
        app:uxsdk_labelsTextColor="@color/black"
        app:uxsdk_widgetTitleTextColor="@color/black"
        app:uxsdk_headerTextColor="@color/blue"
        app:uxsdk_widgetTitleBackground="@color/black_40_percent"
        app:uxsdk_inputBackground="@color/light_gray_300" />
```

### Java Example 
```java
SimulatorControlWidget simulatorControlWidget = findViewById(R.id.widget_simulator);
simulatorControlWidget.setBackgroundColor(getResources().getColor(R.color.white));
simulatorControlWidget.setValueTextColor(getResources().getColor(R.color.red));
simulatorControlWidget.setLabelTextColor(getResources().getColor(R.color.black));
simulatorControlWidget.setTitleTextColor(getResources().getColor(R.color.black));
simulatorControlWidget.setTitleBackground(getResources().getColor(R.color.black_40_percent));
simulatorControlWidget.setInputBackground(getResources().getColor(R.color.light_gray_300));
```



<kbd>[[/images/widgets/simulator/simulator-control/custom_simulator_inactive.png|SimulatorControlWidget|width=300px]]</kbd>  <kbd>[[/images/widgets/simulator/simulator-control/custom_simulator_active.png|SimulatorControlWidget|width=300px]]</kbd>

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_simulatorActiveDrawable` - The drawable used when simulator is running
* `uxsdk_simulatorInactiveDrawable` - The drawable used when simulator is not running
* `uxsdk_widgetTitleTextAppearance` - The appearance of the text in widget's title
* `uxsdk_widgetTitleTextSize` - The size of the text in widget's title
* `uxsdk_widgetTitleTextColor` - The color of the text in widget's title
* `uxsdk_widgetTitleBackground` - The background of the text in widget's title
* `uxsdk_headerTextAppearance` - The appearance of the text in section headers
* `uxsdk_headerTextSize` - The size of the text in section headers
* `uxsdk_headerTextColor` - The color of the text in section headers
* `uxsdk_headerBackground` - The background of the text in section headers

* `uxsdk_labelsTextAppearance` - The appearance of the text in label in each row
* `uxsdk_labelsTextSize` - The size of the text in label in each row
* `uxsdk_labelsTextColor` - The color of the text in label in each row
* `uxsdk_labelsBackground` - The background of the text in label in each row
* `uxsdk_valueTextAppearance` - The appearance of the text in value field in each row
* `uxsdk_valueTextSize` - The size of the text in value field in each row
* `uxsdk_valueTextColor` - The color of the text in value field in each row
* `uxsdk_valueTextBackground` - The background of the text in value field in each row
* `uxsdk_inputTextAppearance` - The appearance of the text in input field in each row
* `uxsdk_inputTextSize` - The size of the text in input field in each row
* `uxsdk_inputTextColor` - The color of the text in input field in each row
* `uxsdk_inputBackground` - The background of the text in input field in each row
* `uxsdk_buttonTextAppearance` - The appearance of the text on the buttons
* `uxsdk_buttonTextSize` - The size of the text on the buttons
* `uxsdk_buttonTextColor` - The color of the text on the buttons
* `uxsdk_buttonBackground` - The background of the buttons
</details>


### APIs
<details>
<summary markdown="span">List of the customization APIs</summary>

* `public void setWorldPositionSectionVisibility(boolean isVisible)` - show hide world position section when simulator is active
* `public boolean isWorldPositionSectionVisible()` - check if the world position section is visible when simulator is active
* `public void setAircraftSectionVisibility(boolean isVisible)` - show hide aircraft section when simulator is active
* `public boolean isAircraftSectionVisible()` - check if the aircraft section is visible when simulator is active
* `public void setAttitudeSectionVisibility(boolean isVisible)` - show hide attitude section when simulator is active
* `public boolean isAttitudeSectionVisible()` - check if the attitude section is visible when simulator is active
* `public void setWindSectionVisibility(boolean isVisible)` - show hide wind simulation section when simulator is active
* `public boolean isWindSectionVisible()` - check if the wind section is visible when simulator is active
* `public void setTitleBackground(@DrawableRes int resourceId)` - set background to the widget title
* `public void setTitleBackground(@Nullable Drawable drawable)` - set background to the widget title
* `@Nullable public Drawable getTitleBackground()` - get background of the widget title
* `public void setSimulatorActiveIcon(@DrawableRes int simulatorActiveIcon)` - set icon for when simulator is active
* `public void setSimulatorActiveIcon(@NonNull Drawable drawable)` set icon for when simulator is active
* `@Nullable public Drawable getSimulatorActiveDrawable()` get icon for when simulator is active
* `public void setSimulatorInactiveIcon(@DrawableRes int inactiveSimulatorIcon)` set icon for when simulator is inactive
* `public void setSimulatorInactiveIcon(@NonNull Drawable drawable)` - set icon for when simulator is inactive
* `@Nullable public Drawable getSimulatorInactiveDrawable()` - get icon for when simulator is inactive
* `public void setTitleTextColor(@NonNull ColorStateList colorStateList)` - set the color state list for widget title text
* `public void setTitleTextColor(@ColorInt int color)` - set the color of the widget title text
* `@Nullable public ColorStateList getTitleTextColors()` - get the current color state list of widget title text
* `@ColorInt public int getTitleTextColor()` - get the current text color of widget title text
* `public void setTitleTextAppearance(@StyleRes int textAppearance)` - set the text appearance of the widget title text
* `public void setTitleTextSize(@Dimension float textSize)` - set the text size of widget title
* `@Dimension public float getTitleTextSize()` - get text size of the widget title
* `public void setValueTextColor(@NonNull ColorStateList colorStateList)` - set color state list for text of all value fields
* `public void setValueTextColor(@ColorInt int color)` - set text color of all value fields
* `@ColorInt public int getValueTextColor()` - get text color used for value fields
* `public void setValueTextAppearance(@StyleRes int textAppearance)` - set text appearance of value fields
* `public void setValueTextSize(@Dimension float textSize)` - set the text size of value fields 
* `@Dimension public float getValueTextSize()` - get the text size of value fields
* `public void setValueBackground(@DrawableRes int resourceId)` - set the background of value fields
* `public void setValueBackground(@Nullable Drawable drawable)` - set the background of value fields
* `@Nullable public Drawable getValueBackground()` - get the background of value fields
* `public void setLabelTextColor(@NonNull ColorStateList colorStateList)` - set text color state list of all label fields
* `public void setLabelTextColor(@ColorInt int color)` - set text color of all the label fields
* `@Nullable public ColorStateList getLabelTextColors()` - get color state list of label fields
* `@ColorInt public int getLabelTextColor()` - get the text color of label
* `public void setLabelTextSize(@Dimension float textSize)` - set text size of label fields
* `@Dimension public float getLabelTextSize()` - get text size of label
* `public void setLabelTextAppearance(@StyleRes int textAppearance)` - set text appearance of label fields
* `public void setLabelBackground(@Nullable Drawable drawable)` - set the background of label fields
* `public void setLabelBackground(@DrawableRes int resourceId)` - set the background of label fields
* `@Nullable public Drawable getLabelBackground()` - get the background of label fields
* `public void setInputTextColor(@NonNull ColorStateList colorStateList)` - set color state list for input fields
* `public void setInputTextColor(@ColorInt int color)` - set text color for input fields
* `@Nullable public ColorStateList getInputTextColors()` - get color state list of input fields
* `@ColorInt public int getInputTextColor()` - get text color of input fields
* `public void setInputTextAppearance(@StyleRes int textAppearance)` - set text apperance of input fields
* `public void setInputBackground(@DrawableRes int resourceId)` - set the background of input fields
* `public void setInputBackground(@Nullable Drawable drawable)` - set the background of input fields
* `@Nullable public Drawable getInputBackground()` - get the background of the input fields
* `public void setInputTextSize(@Dimension float textSize)` - set text size of input fields
* `@Dimension public float getInputTextSize()` - get text size of input fields
* `public void setButtonTextColor(@NonNull ColorStateList colorStateList)` - set text color state list of buttons
* `public void setButtonTextColor(@ColorInt int color)` - set text color of button text
* `@Nullable public ColorStateList getButtonTextColors()` - get color state list of buttons
* `@ColorInt public getButtonTextColor()` - get text color of buttons
* `public void setButtonTextSize(@Dimension float textSize)` - set text size of buttons 
* `@Dimension public float getButtonTextSize()` - get text size of buttons
* `public void setButtonTextAppearance(@StyleRes int textAppearance)` - set text appearance of buttons
* `public void setButtonBackground(@DrawableRes int resourceId)` - set background of buttons
* `public void setButtonBackground(@Nullable Drawable drawable)` - set background of buttons
* `@Nullable public Drawable getButtonBackground()` - get background of buttons
* `public void setHeaderTextColor(@NonNull ColorStateList colorStateList)` - set color state list for header fields text
* `public void setHeaderTextColor(@ColorInt int color)` - set  text color of header fields text
* `@Nullable public ColorStateList getHeaderTextColors()` - get color state list of header fields 
* `@ColorInt public int getHeaderTextColor()` - get text color of header fields
* `public void setHeaderTextSize(@Dimension float textSize)` - set text size of header fields
* `@Dimension public float getHeaderTextSize()` - get text size of header fields
* `public void setHeaderTextAppearance(@StyleRes int textAppearance)` - set text appearance of header fields
* `public void setHeaderBackground(@DrawableRes int resourceId)` - set background of header fields
* `public void setHeaderBackground(@Nullable Drawable drawable)` - set background of header fields
* `@Nullable public Drawable getHeaderBackground()` - get background of header fields
</details>