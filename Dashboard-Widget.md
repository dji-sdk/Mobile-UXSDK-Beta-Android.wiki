The dashboard widget is a compound widget that aggregates important physical state information about the aircraft
into a dashboard. It includes the [CompassWidget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Compass-Widget),
[AltitudeWidget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Altitude-Widget),
[AMSLAltitudeWidget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/AMSL-Altitude-Widget),
[DistanceHomeWidget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Distance-Home-Widget),
[DistanceRCWidget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Distance-RC-Widget),
[HorizontalVelocityWidget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Horizontal-Velocity-Widget),
[VerticalVelocityWidget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Vertical-Velocity-Widget),
and the [VPSWidget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/VPS-Widget).

[[/images/widgets/dashboard/DashboardWidget.gif|DashboardWidget|width=850px|height=84px]]

## Usage
```xml
<dji.ux.beta.core.widget.dashboard.DashboardWidget
    android:id="@+id/widget_dashboard"
    android:layout_width="wrap_content"
    android:layout_height="91dp"/>
```
The ideal dimension ratio for this widget is `476:91` but the width can vary depending on the widget's customizations.

## Customizations
This widget can be customized to match the style of the user's application by using the customizable methods
on all the individual widgets. It can also be customized to include or exclude any of the individual widgets as
required. These customizations can be done using attributes in XML or programmatically using the APIs.

### XML Examples
```xml
<dji.ux.beta.core.widget.dashboard.DashboardWidget
    android:id="@+id/widget_dashboard"
    android:layout_width="wrap_content"
    android:layout_height="91dp"
    android:layout_margin="20dp"
    app:uxsdk_hideWidgets="altitude|amslAltitude|distanceRC|verticalVelocity"/>
```
[[/images/widgets/dashboard/customizedDashboard1.png|DashboardWidget|width=421px|height=108px]]

```xml
<dji.ux.beta.core.widget.dashboard.DashboardWidget
    android:id="@+id/widget_dashboard"
    android:layout_width="wrap_content"
    android:layout_height="91dp"
    android:layout_margin="20dp"
    app:uxsdk_hideWidgets="compass|amslAltitude|distanceHome|horizontalVelocity|VPS" />
```
[[/images/widgets/dashboard/customizedDashboard2.png|DashboardWidget|width=540px|height=80px]]

```xml
<dji.ux.beta.core.widget.dashboard.DashboardWidget
    android:id="@+id/widget_dashboard"
    android:layout_width="wrap_content"
    android:layout_height="91dp"
    android:layout_margin="20dp"
    app:uxsdk_hideWidgets="distanceRC|altitude|VPS" />
```
[[/images/widgets/dashboard/customizedDashboard4.png|DashboardWidget|width=540px|height=104px]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_hideWidgets` - This can be used to exclude widgets from the dashboard as required. This attribute can have any or all of the following as values with a pipe separating them. 
    * `compass` 
    * `altitude` 
    * `amslAltitude` 
    * `distanceHome`
    * `distanceRC`
    * `horizontalVelocity`
    * `verticalVelocity`
    * `VPS`
</details>

### Java Example
```java
DashboardWidget dashboardWidget = findViewById(R.id.widget_dashboard);
dashboardWidget.setAMSLWidgetVisibility(false);
dashboardWidget.setDistanceRCWidgetVisibility(false);
dashboardWidget.setHorizontalVelocityWidgetVisibility(false);
dashboardWidget.getCompassWidget().setAircraftIcon(customAircraftIconDrawable);
dashboardWidget.getAltitudeWidget().setAltitudeTitleTextAppearance(R.style.CustomTheme);
dashboardWidget.getDistanceHomeWidget().setDistanceHomeValueTextAppearance(R.style.CustomTheme);
dashboardWidget.getVerticalVelocityWidget().setUpwardVerticalVelocityIcon(R.drawable.custom_upward_icon);
dashboardWidget.getVPSWidget().setVPSValueEnabledTextColor(getResources().getColor(R.color.green));
```
[[/images/widgets/dashboard/customizedDashboard3.png|DashboardWidget|width=564px|height=108px]]

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public CompassWidget getCompassWidget()` - Get the compass widget object.
* `public AltitudeWidget getAltitudeWidget()` - Get the altitude widget object.
* `public AMSLAltitudeWidget getAMSLAltitudeWidget()` - Get the AMSL altitude widget object.
* `public DistanceHomeWidget getDistanceHomeWidget()` - Get the distance from home widget object.
* `public DistanceRCWidget getDistanceRCWidget()` - Get the distance from RC widget object.
* `public HorizontalVelocityWidget getHorizontalVelocityWidget()` - Get the horizontal velocity widget object.
* `public VerticalVelocityWidget getVerticalVelocityWidget()` - Get the vertical velocity widget object.
* `public VPSWidget getVPSWidget()` - Get the VPS widget object.
* `public void setCompassWidgetVisibility(boolean isVisible)` - Set the visibility of the compass widget object.
* `public void setAltitudeWidgetVisibility(boolean isVisible)` - Set the visibility of the altitude widget object.
* `public void setAMSLAltitudeWidgetVisibility(boolean isVisible)` - Set the visibility of the AMSL altitude widget object.
* `public void setDistanceHomeWidgetVisibility(boolean isVisible)` - Set the visibility of the distance from home widget object.
* `public void setDistanceRCWidgetVisibility(boolean isVisible)` - Set the visibility of the distance from RC widget object.
* `public void setHorizontalVelocityWidgetVisibility(boolean isVisible)` - Set the visibility of the horizontal velocity widget object.
* `public void setVerticalVelocityWidgetVisibility(boolean isVisible)` - Set the visibility of the vertical velocity widget object.
* `public void setVPSWidgetVisibility(boolean isVisible)` - Set the visibility of the VPS widget object.
</details>