The widget can be used for clicking a photo. It also displays the camera photo mode and the storage state errors. Tapping the widget will start clicking photos.
The following images indicate some of the operational states of the widget in the default (widget is non-customized and the connected camera is not Hasselblad) state.

* [[/images/widgets/cameracapture/shootphoto/default_single.png|Shoot Photo|width=60px]] - Default state when photo mode is SINGLE
* [[/images/widgets/cameracapture/shootphoto/default_burst.png|Shoot Photo|width=60px]] - Default state when photo mode is BURST_3
* [[/images/widgets/cameracapture/shootphoto/default_aeb.png|Shoot Photo|width=60px]] - Default state when photo mode is AEB_5
* [[/images/widgets/cameracapture/shootphoto/default_timer.png|Shoot Photo|width=60px]] - Default state when photo mode is INTERVAL_15s
* [[/images/widgets/cameracapture/shootphoto/default_no_sd_card.png|Shoot Photo|width=60px]] - Default state when sd card is not inserted
* [[/images/widgets/cameracapture/shootphoto/default_ssd_full.png|Shoot Photo|width=60px]] - Default state when photo mode is SSD is full

Mavic 2 Pro has a Hasselblad camera. The widget will also indicate when the Mavic 2 Pro is connected by changing the capture widget theme to orange. The images below indicate some of the operational states when Mavic 2 Pro is connected.

* [[/images/widgets/cameracapture/shootphoto/hasselblad_single.png|Shoot Photo|width=60px]] - Default Hasselblad state when photo mode is SINGLE
* [[/images/widgets/cameracapture/shootphoto/hasselblad_burst.png|Shoot Photo|width=60px]] - Default Hasselblad state when photo mode is BURST_14
* [[/images/widgets/cameracapture/shootphoto/hasselblad_aeb.png|Shoot Photo|width=60px]] - Default Hasselblad state when photo mode is AEB_3
* [[/images/widgets/cameracapture/shootphoto/hasselblad_timer.png|Shoot Photo|width=60px]] - Default Hasselblad state when photo mode is INTERVAL_20s
* [[/images/widgets/cameracapture/shootphoto/hasselblad_no_sd_card.png|Shoot Photo|width=60px]] - Default Hasselblad state when sd card is not inserted
* [[/images/widgets/cameracapture/shootphoto/hasselblad_slow_internal.png|Shoot Photo|width=60px]] - Default Hasselblad state when internal storage is slow
### Usage
```xml
<dji.ux.beta.cameracore.widget.cameracapture.shootphoto.ShootPhotoWidget
   android:id="@+id/widget_shoot_photo"
   android:layout_width="75dp"
   android:layout_height="75dp" />
```

### Customizations

The widget can be customized by the user to serve their purpose and theme.

### Example 
```xml 
<dji.ux.beta.cameracore.widget.cameracapture.shootphoto.ShootPhotoWidget
   android:id="@+id/widget_shoot_photo"
   android:layout_width="75dp"
   android:layout_height="75dp"
   app:uxsdk_shootPhotoStartIcon="@drawable/shape_circle"
   app:uxsdk_progressRingColor="@color/green_material_800_67_percent"/>
```

### Java Example 
```java
ShootPhotoWidget shootPhotoWidget = findViewById(R.id.widget_shoot_photo);
shootPhotoWidget.setShootPhotoStartIcon(getResources().getDrawable(R.drawable.shape_circle));
shootPhotoWidget.setProgressRingColor(getResources().getColor(R.color.green_material_800_67_percent));
```

* [[/images/widgets/cameracapture/shootphoto/custom_single.png|Shoot Photo|width=60px]] - Customized state when photo mode is SINGLE
* [[/images/widgets/cameracapture/shootphoto/custom_stop_shooting.png|Shoot Photo|width=60px]] - Customized stop shooting photo state
* [[/images/widgets/cameracapture/shootphoto/custom_aeb.png|Shoot Photo|width=60px]] - Custom state when photo mode is AEB_3
* [[/images/widgets/cameracapture/shootphoto/custim_timer.png|Shoot Photo|width=60px]] - Custom state when photo mode is INTERVAL_20s
* [[/images/widgets/cameracapture/shootphoto/custom_no_sd_card.png|Shoot Photo|width=60px]] - Custom state when sd card is not inserted



### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_cameraIndex` - The camera index to which the widget should react
* `uxsdk_progressRingColor` - The color of the progress ring
* `uxsdk_progressRingHasselbladColor` - The color of the progress ring when a product with Hasselblad camera is connected
* `uxsdk_shootPhotoStartIcon` - The start shooting photo icon
* `uxsdk_shootPhotoStopIcon` - The stop shooting photo icon
* `uxsdk_shootPhotoStartHasselbladIcon` - The start shooting photo icon when a product with Hasselblad camera is connected
* `uxsdk_shootPhotoStopHasselbladIcon` - The stop shooting photo icon when a product with Hasselblad camera is connected
* `uxsdk_ssdFullIcon` - The icon to show SSD is full
* `uxsdk_ssdSlowIcon` - The icon to show SSD is slow
* `uxsdk_ssdNotInsertedIcon` - The icon to show SSD is not inserted
* `uxsdk_sdCardFullIcon` - The icon to show SD Card is full
* `uxsdk_sdCardSlowIcon` - The icon to show SD Card is slow
* `uxsdk_sdCardNotInsertedIcon` - The icon to show SD Card is not inserted
* `uxsdk_internalStorageFullIcon` - The icon to show internal storage is full
* `uxsdk_internalStorageSlowIcon` - The icon to show internal storage is slow
* `uxsdk_internalStorageNotInsertedIcon` - The icon to show internal storage is not inserted
* `uxsdk_foregroundIconBackground` - The background of the storage state/photo mode icon

</details>


### APIs
<details>
<summary markdown="span">List of the customization APIs</summary>

* `public void setCameraIndex(@NonNull CameraIndex cameraIndex)` - set the camera index for which the widget should react
* `@NonNull public CameraIndex getCameraIndex()` - get the camera index for which the widget is reacting
* `public void setStartShootPhotoDrawable(@DrawableRes int resourceId)` - set the start shooting photo drawable
* `public void setStartShootPhotoDrawable(@Nullable Drawable drawable)` - set the start shooting photo drawable
* `@Nullable public Drawable getStartShootPhotoDrawable()` - get the current start shooting photo drawable
* `public void setStopShootPhotoDrawable(@DrawableRes int resourceId)` - set the stop shooting photo drawable
* `public void setStopShootPhotoDrawable(@Nullable Drawable drawable)` - set the stop shooting photo drawable
* `@Nullable public Drawable getStopShootPhotoDrawable()` - get the current stop shooting photo drawable

* `public void setStartShootHasselbladPhotoDrawable(@DrawableRes int resourceId)` - set the start shooting photo drawable when a product with Hasselblad camera is connected. Currently on Mavic 2 Pro
* `public void setStartShootHasselbladPhotoDrawable(@Nullable Drawable drawable)` - set the start shooting photo drawable when a product with Hasselblad camera is connected. Currently on Mavic 2 Pro
* `@Nullable public Drawable getStartShootHasselbladPhotoDrawable()` - get the current start shooting photo drawable when a product with Hasselblad camera is connected. Currently on Mavic 2 Pro
* `public void setStopShootHasselbladPhotoDrawable(@DrawableRes int resourceId)` - set the stop shooting photo drawable for Hasselblad camera. Currently on Mavic 2 Pro
* `public void setStopShootHasselbladPhotoDrawable(@Nullable Drawable drawable)` - set the stop shooting photo drawable for Hasselblad camera. Currently on Mavic 2 Pro
* `@Nullable public Drawable getStopShootHasselbladPhotoDrawable()` - get the current stop shooting photo drawable for Hasselblad camera. Currently on Mavic 2 Pro

* `public void setInternalStorageIcon(@NonNull StorageIconState storageIconState, @DrawableRes int resourceId)` - set the storage state icon for internal storage
* `public void setInternalStorageIcon(@NonNull StorageIconState storageIconState, @DrawableRes int resourceId)` - set the storage state icon for internal storage
* `@Nullable public Drawable getInternalStorageIcon(@NonNull StorageIconState storageIconState)` - get the storage state icon for internal storage

* `public void setSDCardStorageIcon(@NonNull StorageIconState storageIconState, @DrawableRes int resourceId)` - set the storage state icon for SD Card
* `public void setSDCardStorageIcon(@NonNull StorageIconState storageIconState, @DrawableRes int resourceId)` - set the storage state icon for SD Card
* `@Nullable public Drawable getSDCardStorageIcon(@NonNull StorageIconState storageIconState)` - get the storage state icon for SD Card

* `public void setSSDStorageIcon(@NonNull StorageIconState storageIconState, @DrawableRes int resourceId)` - set the storage state icon for SSD storage
* `public void setSSDStorageIcon(@NonNull StorageIconState storageIconState, @DrawableRes int resourceId)` - set the storage state icon for SSD storage
* `@Nullable public Drawable getSSDStorageIcon(@NonNull StorageIconState storageIconState)` - get the storage state icon for SSD storage

* `public void setForegroundIconBackground(@DrawableRes int resourceId)` - Set the background of storage state or photo mode icon
* `public void setForegroundIconBackground(@Nullable Drawable drawable)` - Set the background of storage state or photo mode icon
* `@Nullable public void getForegroundIconBackground(@Nullable Drawable drawable)` - Get the background of storage state or photo mode icon

* `public void setProgressRingColor(@ColorInt int color)` - Set the color of the progress ring
* `@ColorInt public int getProgressRingColor()` - Get the color of the progress ring

* `public void setProgressRingHasselbladColor(@ColorInt int color)` - Set the color of the progress ring when a product with Hasselblad camera is connected
* `@ColorInt public int getProgressRingHasselbladColor()` - Get the color of the progress ring when a product with Hasselblad camera is connected



</details>