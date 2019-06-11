The VisionWidget shows the current state of the vision system. There are two different vision systems that are used by different aircraft. Older aircraft use the VisionSystemStatus which has three states that indicate whether the system is enabled and working correctly. Newer aircraft such as the Mavic 2 and Mavic 2 Enterprise have an omnidirectional vision system, which means they use the AvoidanceSensorStatus to indicate which directions are enabled and working correctly.

[[/images/widgets/vision/vision_widget.gif|Vision Widget]]

## **VisionSystemStatus states**
* `NORMAL` The vision system is functioning normally.
* `DISABLED` The vision system is not available. This could be due to the flight mode, tap mode, tracking mode, draw status, or hardware failure.
* `CLOSED` Obstacle avoidance is disabled by the user.

|Normal|Disabled|Closed|
|------|--------|------|
|[[/images/widgets/vision/ic_topbar_visual_nor.png]]|[[/images/widgets/vision/ic_topbar_visual_error_exclamation.png]]|[[/images/widgets/vision/ic_topbar_visual_error_R.png]]|

## **AvoidanceSensorStatus states**
* `ALL` All vision systems are available.
* `FRONT_BACK` Only forward and backward vision systems are available. Left and right vision systems are only available in ActiveTrack mode and Tripod Mode.
* `DISABLED` The vision system is not available. This could be due to the flight mode, tap mode, tracking mode, draw status, or hardware failure.
* `CLOSED` Obstacle avoidance is disabled by the user.

|All|Front_Back|Disabled|Closed|
|---|----------|--------|------|
|[[/images/widgets/vision/ic_avoid_normal_all.png]]|[[/images/widgets/vision/ic_vision_front_end.png]]|[[/images/widgets/vision/ic_avoid_disable_all.png]]|[[/images/widgets/vision/ic_avoid_disable_all.png]]|

## Usage
```xml
<dji.ux.beta.widget.vision.VisionWidget
    android:id="@+id/widget_vision"
    android:layout_width="22dp"
    android:layout_height="wrap_content" />
```

## Customizations
The icons can be customized to match the style of the user's application.

### XML Example
```xml
<dji.ux.beta.widget.vision.VisionWidget
    android:id="@+id/widget_vision"
    android:layout_width="22dp"
    android:layout_height="wrap_content"
    app:uxsdk_normalVisionIcon="@drawable/ic_visibility_white_24dp"
    app:uxsdk_disabledVisionIcon="@drawable/ic_visibility_off_gray_24dp"
    app:uxsdk_closedVisionIcon="@drawable/ic_visibility_off_red_24dp"
    app:uxsdk_allAvoidanceIcon="@drawable/ic_visibility_green_24dp"
    app:uxsdk_frontBackAvoidanceIcon="@drawable/ic_visibility_white_24dp"
    app:uxsdk_disabledAvoidanceIcon="@drawable/ic_visibility_off_gray_24dp"
    app:uxsdk_closedAvoidanceIcon="@drawable/ic_visibility_off_red_24dp" />
```

[[/images/widgets/vision/vision_widget_custom.gif|Customized Vision Widget]]

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_normalVisionIcon` - The icon that is displayed when the VisionSystemStatus is NORMAL
* `uxsdk_disabledVisionIcon` - The icon that is displayed when the VisionSystemStatus is DISABLED
* `uxsdk_closedVisionIcon` - The icon that is displayed when the VisionSystemStatus is CLOSED
* `uxsdk_allAvoidanceIcon` - The icon that is displayed when the AvoidanceSensorStatus is ALL
* `uxsdk_frontBackAvoidanceIcon` - The icon that is displayed when the AvoidanceSensorStatus is FRONT_BACK
* `uxsdk_closedAvoidanceIcon` - The icon that is displayed when the AvoidanceSensorStatus is CLOSED
* `uxsdk_disabledAvoidanceIcon` - The icon that is displayed when the AvoidanceSensorStatus is DISABLED
* `uxsdk_visionIconBackground` - The background of the vision icon
</details>

### Java Example
```java
VisionWidget visionWidget = new VisionWidget(getContext());
visionWidget.setVisionIcon(VisionWidgetModel.VisionSystemStatus.NORMAL, R.drawable.ic_visibility_white_24dp);
visionWidget.setVisionIcon(VisionWidgetModel.VisionSystemStatus.DISABLED, R.drawable.ic_visibility_off_gray_24dp);
visionWidget.setVisionIcon(VisionWidgetModel.VisionSystemStatus.CLOSED, R.drawable.ic_visibility_off_red_24dp);
visionWidget.setAvoidanceIcon(VisionWidgetModel.AvoidanceSensorStatus.ALL, R.drawable.ic_visibility_green_24dp);
visionWidget.setAvoidanceIcon(VisionWidgetModel.AvoidanceSensorStatus.FRONT_BACK, R.drawable.ic_visibility_white_24dp);
visionWidget.setAvoidanceIcon(VisionWidgetModel.AvoidanceSensorStatus.DISABLED, R.drawable.ic_visibility_off_gray_24dp);
visionWidget.setAvoidanceIcon(VisionWidgetModel.AvoidanceSensorStatus.CLOSED, R.drawable.ic_visibility_off_red_24dp);
```
### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `public void setVisionIcon(@NonNull VisionSystemStatus status, @DrawableRes int resourceId)` - Sets the icon to the given image when the VisionSystemStatus is the given value.
* `public void setVisionIcon(@NonNull VisionSystemStatus status, @Nullable Drawable drawable)` - Sets the icon to the given image when the VisionSystemStatus is the given value.
* `@Nullable public Drawable getVisionIcon(@NonNull VisionSystemStatus status)` - Gets the image that the icon will change to when the VisionSystemStatus is the given value.
* `public void setAvoidanceIcon(@NonNull AvoidanceSensorStatus status, @DrawableRes int resourceId)` - Sets the icon to the given image when the AvoidanceSensorStatus is the given value.
* `public void setAvoidanceIcon(@NonNull AvoidanceSensorStatus status, @Nullable Drawable drawable)` - Sets the icon to the given image when the AvoidanceSensorStatus is the given value.
* `@Nullable public Drawable getAvoidanceIcon(@NonNull AvoidanceSensorStatus status)` - Gets the image that the icon will change to when the AvoidanceSensorStatus is the given value.
* `public void setIconBackground(@DrawableRes int resourceId)` - Sets the background of the icon to the given image.
* `public void setIconBackground(@Nullable Drawable drawable)` - Sets the background of the icon to the given image.
* `@Nullable public Drawable getIconBackground()` - Gets the background of the icon.
</details>