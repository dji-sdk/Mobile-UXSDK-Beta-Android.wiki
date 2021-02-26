**(Updated widget in develop branch)**

Camera Config Exposure Value Widget is created using [[Base Camera Config Widget| Base-Camera-Config-Widget]] and shows the camera's current exposure compensation value.

<kbd>[[/images/widgets/cameraconfig/ev/ic_ev_def2.png|EV|width=100px]]</kbd> 

## Usage
```xml
<dji.ux.beta.visualcamera.widget.cameraconfig.ev.CameraConfigEVWidget
        android:id="@+id/widget_camera_config_ev"
        android:layout_width="wrap_content"
        android:layout_height="50dp" />
```
## Customizations

The widget can be customized by the user to serve their purpose and theme. It supports all the customizations that its parent [[Base Camera Config Widget| Base-Camera-Config-Widget]] does. The customizations can be done using attributes in XML or programmatically using the APIs.

### XML Example 
```xml 
<dji.ux.beta.visualcamera.widget.cameraconfig.ev.CameraConfigEVWidget
        android:id="@+id/widget_camera_config_ev"
        android:layout_width="wrap_content"
        android:layout_height="50dp" 
        android:background="@color/white"
        app:uxsdk_label_text_color="@color/black"
        app:uxsdk_value_normal_color="@color/blue"/>
```
<kbd>[[/images/widgets/cameraconfig/ev/ic_ev_custom.png|EV|width=100px]]</kbd> 

### Attributes
<details open> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react.
* `uxsdk_lensType` - The type of lens to which the widget should react.

</details>

### Kotlin Example 
```java
val cameraConfigEVWidget = findViewById<CameraConfigWBWidget>(R.id.widget_camera_config_ev)
cameraConfigEVWidget.setBackgroundColor(getResources().getColor(R.color.white))
cameraConfigEVWidget.labelTextColor = getResources().getColor(R.color.black)
cameraConfigEVWidget.normalValueColor = getResources().getColor(R.color.blue)
```

### Java Example 
```java
CameraConfigEVWidget cameraConfigEVWidget = findViewById(R.id.widget_camera_config_ev);
cameraConfigEVWidget.setBackgroundColor(getResources().getColor(R.color.white));
cameraConfigEVWidget.setLabelTextColor(getResources().getColor(R.color.black));
cameraConfigEVWidget.setNormalValueColor(getResources().getColor(R.color.blue));
```


### APIs
<details> 
<summary markdown="span">List of the customization APIs</summary>

* `var cameraIndex: CameraIndex` - The camera index for which the widget should react.
* `var lensType: LensType` - The type of the lens the widget is reacting to.

</details>

### Hooks
The widget provides hooks for users to add functionality based on state changes in the widget. 
The Camera Config Exposure Value widget provides the following hooks
1. `ModelState` - Provides hooks for events received by the widget from the widget model.
   * `data class ProductConnected(val isConnected: Boolean) : ModelState()` - Event when product is connected or disconnected.
   * `data class EVStateUpdated(val cameraConfigEVState: CameraConfigEVState) : ModelState()` - Event when camera exposure value state is updated.

The user can subscribe to this using `public override fun getWidgetStateUpdate(): Flowable<ModelState>`.