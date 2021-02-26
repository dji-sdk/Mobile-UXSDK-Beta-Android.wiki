**(Updated widget in develop branch)**

Camera Config Aperture Widget is created using [[Base Camera Config Widget| Base-Camera-Config-Widget]] and shows the camera's current aperture.

<kbd>[[/images/widgets/cameraconfig/aperture/ic_aperture_default.png|Aperture|width=100px]]</kbd> 

## Usage
```xml
<dji.ux.beta.visualcamera.widget.cameraconfig.aperture.CameraConfigApertureWidget
        android:id="@+id/widget_camera_config_aperture"
        android:layout_width="wrap_content"
        android:layout_height="35dp" />
```
## Customizations

The widget can be customized by the user to serve their purpose and theme. It supports all the customizations that its parent [[Base Camera Config Widget| Base-Camera-Config-Widget]] does. The customizations can be done using attributes in XML or programmatically using the APIs.

### XML Example 
```xml 
<dji.ux.beta.visualcamera.widget.cameraconfig.aperture.CameraConfigApertureWidget
        android:id="@+id/widget_camera_config_aperture"
        android:layout_width="wrap_content"
        android:layout_height="35dp"
        android:background="@color/white"
        app:uxsdk_value_normal_color="@color/red"
        app:uxsdk_label_text_color="@color/black" />
```


<kbd>[[/images/widgets/cameraconfig/aperture/ic_aperture_custom.png|Aperture|width=100px]]</kbd> 

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react.
* `uxsdk_lensType` - The type of lens to which the widget should react.
</details>


### Kotlin Example
```kotlin
val cameraConfigApertureWidget = findViewById<CameraConfigApertureWidget>(R.id.widget_camera_config_aperture)
cameraConfigApertureWidget.setBackgroundColor(resources.getColor(R.color.white))
cameraConfigApertureWidget.labelTextColor = resources.getColor(R.color.black)
cameraConfigApertureWidget.normalValueColor = resources.getColor(R.color.red)
```

### Java Example 
```java
CameraConfigApertureWidget cameraConfigApertureWidget = findViewById(R.id.widget_camera_config_aperture);
cameraConfigApertureWidget.setBackgroundColor(getResources().getColor(R.color.white));
cameraConfigApertureWidget.setLabelTextColor(getResources().getColor(R.color.black));
cameraConfigApertureWidget.setNormalValueColor(getResources().getColor(R.color.red));
```

### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `var cameraIndex: CameraIndex` - The camera index for which the widget should react.
* `var lensType: LensType` - The type of the lens the widget is reacting to.

</details>

### Hooks
The widget provides hooks for users to add functionality based on state changes in the widget. 
The Camera Config Aperture widget provides the following hooks
1. `ModelState` - Provides hooks for events received by the widget from the widget model.
   * `data class ProductConnected(val isConnected: Boolean) : ModelState()` - Event when product is connected or disconnected.
   * `data class ApertureStateUpdated(val apertureState: CameraConfigApertureState) : ModelState()` - Event when camera aperture state is updated.

The user can subscribe to this using `public override fun getWidgetStateUpdate(): Flowable<ModelState>`.