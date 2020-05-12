This widget can be used to switch between Shoot Photo Mode and Record Video Mode. There are two states

| Icon | Description |
| --- | ----------- |
| [[/images/widgets/cameracontrols/photovideoswitch/ic_photo_to_video.png\|Photo Video Switch Widget\|width=60px]] | Shoot Photo Mode |
| [[/images/widgets/cameracontrols/photovideoswitch/ic_video_to_photo.png\|Photo Video Switch Widget\|width=60px]] | Record Video Mode |


### Usage
```xml
<dji.ux.beta.cameracore.widget.cameracontrols.photovideoswitch.PhotoVideoSwitchWidget
     android:id="@+id/widget_camera_control_photo_video_switch"
     android:layout_width="100dp"
     android:layout_height="100dp"/>
```

### Customizations
The widget can be customized by the user to serve their purpose and theme.

### Example

```xml
<dji.ux.beta.cameracore.widget.cameracontrols.photovideoswitch.PhotoVideoSwitchWidget
     android:id="@+id/widget_camera_control_photo_video_switch"
     app:photoModeIcon="@drawable/ic_custom_photo_mode"
     app:videoModeIcon="@drawable/ic_custom_video_mode"
     android:layout_width="100dp"
     android:layout_height="100dp"/>
```
### Java Example
```java
PhotoVideoSwitchWidget photoVideoSwitchWidget = findViewById(R.id.widget_camera_control_photo_video_switch);
photoVideoSwitchWidget.setPhotoModeIcon(getResources().getDrawable(R.drawable.ic_custom_photo_mode));
photoVideoSwitchWidget.setVideoModeIcon(getResources().getDrawable(R.drawable.ic_custom_video_mode));
```



| Icon | Description |
| --- | ----------- |
| [[/images/widgets/cameracontrols/photovideoswitch/ic_custom_photo.png\|Photo Video Switch Widget\|width=60px]] | Shoot Photo Mode |
| [[/images/widgets/cameracontrols/photovideoswitch/ic_custom_video.png\|Photo Video Switch Widget\|width=60px]] | Record Video Mode |

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react
* `uxsdk_iconBackground` - The background of the icon
* `uxsdk_photoModeIcon` - The icon to be shown for photo mode
* `uxsdk_videoModeIcon` - The icon to be shown for video mode

</details>


### APIs
<details>
<summary markdown="span">List of the customization APIs</summary>

* `public void setCameraIndex(@NonNull CameraIndex cameraIndex)` - set the camera index for which the widget should react
* `@NonNull public CameraIndex getCameraIndex()` - get the camera index for which the widget is reacting
* `public void setPhotoModeIcon(@DrawableRes int resourceId)` - Set the icon when the widget is in photo mode
* `public void setPhotoModeIcon(@Nullable Drawable drawable)` - Set the icon when the widget is in photo mode
* `@Nullable public Drawable getPhotoModeIcon()` - Get the icon when the widget is in photo mode
* `public void setVideoModeIcon(@DrawableRes int resourceId)` - Set the icon when the widget is in video mode
* `public void setVideoModeIcon(@Nullable Drawable drawable)` - Set the icon when the widget is in video mode
* `@Nullable public Drawable getVideoModeIcon()` - Get the icon when the widget is in video mode
* `public void setIconBackground(@DrawableRes int resourceId)` - Set the background of the icon 
* `public void setIconBackground(@Nullable Drawable drawable)` - Set the background of the icon 
* `@Nullable public Drawable getIconBackground()` - Get the background of icon


</details>
