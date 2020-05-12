The compass widget aggregates the attitude and location data received from the aircraft into one widget.
This includes the following - 
* Position of the aircraft relative to the pilot
* Distance of the aircraft from the pilot
* Heading of the aircraft relative to the pilot
* True north relative to the pilot and the aircraft
* The aircraft's last recorded home location
* Attitude (roll, pitch and yaw) of the aircraft
* Yaw of the gimbal

The pilot's position is determined by the location of the pilot's mobile device and the location of the RC. The center of the compass is determined by this location.

[[/images/widgets/compass/compass.gif|CompassWidget|width=258px|height=222px]]

## Usage
```xml
<dji.ux.beta.core.widget.compass.CompassWidget
    android:id="@+id/widget_compass"
    android:layout_width="100dp"
    android:layout_height="100dp"/>
```
The ideal dimension ratio for this widget is `1:1`.

## Customizations
The UI elements can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.core.widget.compass.CompassWidget
    android:id="@+id/widget_compass"
    android:layout_width="100dp"
    android:layout_height="100dp"
    app:uxsdk_homeIcon="@drawable/ic_home_custom"
    app:uxsdk_rcLocationIcon="@drawable/compass_rc_custom"
    app:uxsdk_aircraftIcon="@drawable/ic_aircraft_custom"
    app:uxsdk_gimbalYawIcon="@drawable/ic_gimbal_yaw_custom"
    app:uxsdk_northIcon="@drawable/ic_north_custom"
    app:uxsdk_innerCirclesIcon="@drawable/ic_inner_circles_custom"
    app:uxsdk_compassBackgroundIcon="@drawable/ic_background_custom"
    app:uxsdk_aircraftAttitudeIcon="@drawable/compass_attitude_custom"
    app:uxsdk_visualCompassViewStrokeWidth="3dp"
    app:uxsdk_visualCompassViewLineColor="@color/pink"
    app:uxsdk_visualCompassViewLineInterval="100"
    app:uxsdk_visualCompassViewNumberOfLines="5"
    app:uxsdk_gimbalYawViewStrokeWidth="3dp"
    app:uxsdk_gimbalYawViewYawColor="@color/green"
    app:uxsdk_gimbalYawViewBlinkColor="@color/white"
    app:uxsdk_gimbalYawViewInvalidColor="@color/orange"/>
```
[[/images/widgets/compass/customizedCompass.gif|CompassWidget|width=258px|height=222px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_homeIcon` - The drawable for the home icon.
* `uxsdk_rcLocationIcon` - The drawable for the RC location icon.
* `uxsdk_aircraftIcon` - The drawable for the aircraft icon.
* `uxsdk_gimbalYawIcon` - The drawable for the gimbal yaw icon.
* `uxsdk_northIcon` - The drawable for the north icon.
* `uxsdk_innerCirclesIcon` - The drawable for the inner circles icon in the compass background.
* `uxsdk_compassBackgroundIcon` - The drawable for the background of the compass.
* `uxsdk_aircraftAttitudeIcon` - The drawable for the aircraft attitude, preferably as a progress bar.
* `uxsdk_visualCompassViewStrokeWidth` - Stroke width for the lines in the compass background (from 1 to 4).
* `uxsdk_visualCompassViewLineColor` - Line color for the lines in the compass background.
* `uxsdk_visualCompassViewLineInterval` - Line interval between the lines in the compass background (1 or higher).
* `uxsdk_visualCompassViewNumberOfLines` - Number of lines in the compass background (3 or higher).
* `uxsdk_gimbalYawViewStrokeWidth` - Stroke width for the lines in the gimbal yaw view (from 1 to 4).
* `uxsdk_gimbalYawViewYawColor` - Color for the yaw in the gimbal yaw view.
* `uxsdk_gimbalYawViewInvalidColor` - Color for invalid yaw in the gimbal yaw view.
* `uxsdk_gimbalYawViewBlinkColor` - Color for the blinking warning in the gimbal yaw view.
</details>

### Java Example
```java
CompassWidget compassWidget = findViewById(R.id.widget_compass);
compassWidget.setHomeIcon(R.drawable.ic_home_custom);
compassWidget.setHomeIconBackground(customBackgroundDrawable);
compassWidget.setRCLocationIcon(customCompassRCDrawable);
compassWidget.setAircraftIcon(R.drawable.ic_compass_aircraft_custom);
compassWidget.setGimbalYawIcon(customGimbalYawIconDrawable);
compassWidget.setNorthIcon(R.drawable.ic_north_custom);
compassWidget.setInnerCirclesIcon(customInnerCirclesDrawable);
compassWidget.setCompassBackgroundIcon(R.drawable.custom_background_icon);
compassWidget.setAircraftAttitudeIcon(customProgressDrawableIcon);
compassWidget.setVisualCompassViewStrokeWidth(3f);
compassWidget.setVisualCompassViewLineColor(getResources().getColor(R.color.pink));
compassWidget.setVisualCompassViewLineInterval(100);
compassWidget.setVisualCompassViewNumberOfLines(5);
compassWidget.setGimbalYawViewStrokeWidth(3f);
compassWidget.setGimbalYawViewYawColor(getResources().getColor(R.color.green));
compassWidget.setGimbalYawViewInvalidColor(getResources().getColor(R.color.white));
compassWidget.setGimbalYawViewBlinkColor(getResources().getColor(R.color.orange));
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setHomeIcon(@DrawableRes int resourceId)` - Set the resource ID for the home icon.
* `public void setHomeIcon(@Nullable Drawable icon)` - Set the drawable resource for the home icon.
* `public Drawable getHomeIcon()` - Get the drawable resource for the home icon.
* `public void setHomeIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the home icon's background.
* `public void setHomeIconBackground(@Nullable Drawable background)` - Set the drawable resource for the home icon's background.
* `public Drawable getHomeIconBackground()` - Get the background drawable resource for the home icon.
* `public void setRCLocationIcon(@DrawableRes int resourceId)` - Set the resource ID for the RC location icon.
* `public void setRCLocationIcon(@Nullable Drawable icon)` - Set the drawable resource for the RC location icon.
* `public Drawable getRCLocationIcon()` - Get the drawable resource for the RC location icon.
* `public void setRCLocationIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the RC location icon's background.
* `public void setRCLocationIconBackground(@Nullable Drawable background)` - Set the drawable resource for the RC location icon's background.
* `public Drawable getRCLocationIconBackground()` - Get the background drawable resource for the RC location icon.
* `public void setAircraftIcon(@DrawableRes int resourceId)` - Set the resource ID for the aircraft icon.
* `public void setAircraftIcon(@Nullable Drawable icon)` - Set the drawable resource for the aircraft icon.
* `public Drawable getAircraftIcon()` - Get the drawable resource for the aircraft icon.
* `public void setAircraftIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the aircraft icon's background.
* `public void setAircraftIconBackground(@Nullable Drawable background)` - Set the drawable resource for the aircraft icon's background.
* `public Drawable getAircraftIconBackground()` - Get the background drawable resource for the aircraft icon.
* `public void setGimbalYawIcon(@DrawableRes int resourceId)` - Set the resource ID for the gimbal yaw icon.
* `public void setGimbalYawIcon(@Nullable Drawable icon)` - Set the drawable resource for the gimbal yaw icon.
* `public Drawable getGimbalYawIcon()` - Get the drawable resource for the gimbal yaw icon.
* `public void setGimbalYawIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the gimbal yaw icon's background.
* `public void setGimbalYawIconBackground(@Nullable Drawable background)` - Set the drawable resource for the gimbal yaw icon's background.
* `public Drawable getGimbalYawIconBackground()` - Get the background drawable resource for the gimbal yaw icon.
* `public void setNorthIcon(@DrawableRes int resourceId)` - Set the resource ID for the north icon.
* `public void setNorthIcon(@Nullable Drawable icon)` - Set the drawable resource for the north icon.
* `public Drawable getNorthIcon()` - Get the drawable resource for the north icon.
* `public void setNorthIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the north icon's background.
* `public void setNorthIconBackground(@Nullable Drawable background)` - Set the drawable resource for the north icon's background.
* `public Drawable getNorthIconBackground()` - Get the background drawable resource for the north icon.
* `public void setInnerCirclesIcon(@DrawableRes int resourceId)` - Set the resource ID for the inner circles icon.
* `public void setInnerCirclesIcon(@Nullable Drawable icon)` - Set the drawable resource for the inner circles icon.
* `public Drawable getInnerCirclesIcon()` - Get the drawable resource for the inner circles icon.
* `public void setInnerCirclesIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the inner circles icon's background.
* `public void setInnerCirclesIconBackground(@Nullable Drawable background)` - Set the drawable resource for the inner circles icon's background.
* `public Drawable getInnerCirclesIconBackground()` - Get the background drawable resource for the inner circles icon.
* `public void setCompassBackgroundIcon(@DrawableRes int resourceId)` - Set the resource ID for the compass background icon.
* `public void setCompassBackgroundIcon(@Nullable Drawable icon)` - Set the drawable resource for the compass background icon.
* `public Drawable getCompassBackgroundIcon()` - Get the drawable resource for the compass background icon.
* `public void setCompassBackgroundIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the compass background icon's background.
* `public void setCompassBackgroundIconBackground(@Nullable Drawable background)` - Set the drawable resource for the compass background icon's background.
* `public Drawable getCompassBackgroundIconBackground()` - Get the background drawable resource for the compass background icon.
* `public void setAircraftAttitudeIcon(@Nullable Drawable icon)` - Set the drawable resource for the aircraft attitude icon.
* `public Drawable getAircraftAttitudeIcon()` - Get the drawable resource for the aircraft attitude icon.
* `public void setAircraftAttitudeIconBackground(@DrawableRes int resourceId)` - Set the resource ID for the aircraft attitude icon's background.
* `public void setAircraftAttitudeIconBackground(@Nullable Drawable background)` - Set the drawable resource for the aircraft attitude icon's background.
* `public Drawable getAircraftAttitudeIconBackground()` - Get the background drawable resource for the aircraft attitude icon.
* `public void setVisualCompassViewStrokeWidth(@FloatRange(from = 1.0, to = VisualCompassView.MAX_LINE_WIDTH) float strokeWidth)` - Set the stroke width for the lines in the visual compass view.
* `public void setVisualCompassViewLineColor(@ColorInt int color)` - Set the color for the lines in the visual compass view.
* `public void setVisualCompassViewLineInterval(@IntRange(from = 1) int interval)` - Set the interval between the lines in the visual compass view.
* `public void setVisualCompassViewNumberOfLines(@IntRange(from = 3) int numberOfLines)` - Set the number of lines to be drawn in the visual compass view.
* `public void setGimbalYawViewStrokeWidth(@FloatRange(from = 1.0, to = GimbalYawView.MAX_LINE_WIDTH) float strokeWidth)` - Set the stroke width for the lines in the gimbal yaw view.
* `public void setGimbalYawViewYawColor(@ColorInt int color)` - Set the yaw color in the gimbal yaw view.
* `public void setGimbalYawViewInvalidColor(@ColorInt int color)` - Set the invalid color in the gimbal yaw view.
* `public void setGimbalYawViewBlinkColor(@ColorInt int color)` - Set the blink color in the gimbal yaw view.
</details>