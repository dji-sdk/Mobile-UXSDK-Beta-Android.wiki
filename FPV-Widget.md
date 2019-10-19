The FPVWidget shows the video feed from the camera. 

[[/images/widgets/fpv/fpv.png|FPVWidget]]

In addition, the following overlays are available:

| Image | Description |
| ---- | ----------- |
| [[/images/widgets/fpv/camera-name.png]] | A text view which displays the camera name on top of the video feed. |
| [[/images/widgets/fpv/camera-side.png]] | A text view which displays the camera side (port or starboard) on top of the video feed when applicable. |
| [[/images/widgets/fpv/grid-lines.png]] | The grid line overlay which will show the GridLineView on top of the video feed. |
| [[/images/widgets/fpv/center-point.png]] | The center point overlay which will show the CenterPointView on top of the video feed. |

This widget also contains an instance of FPVInteractionWidget.

## Usage
```xml
<dji.ux.beta.widget.fpv.FPVWidget
        android:id="@+id/widget_fpv"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```

### APIs
* `@NonNull public FPVInteractionWidget getFPVInteractionWidget()` - Gets the [FPV Interaction Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/FPV-Interaction-Widget) that is contained within the FPV Widget

## Customizations
Each of the overlays can be enabled or disabled, and can be customized to match the style of the user's application. The FPVInteractionWidget can also be disabled or customized.

### XML Example
```xml
<dji.ux.beta.widget.fpv.FPVWidget
    android:id="@+id/widget_fpv"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:uxsdk_sourceCameraNameVisibility="true"
    app:uxsdk_cameraNameTextAppearance="@style/CustomTheme"
    app:uxsdk_cameraNameTextColor="@color/green"
    app:uxsdk_sourceCameraSideVisibility="true"
    app:uxsdk_cameraSideTextAppearance="@style/CustomTheme"
    app:uxsdk_cameraSideTextColor="@color/green"
    app:uxsdk_centerPointEnabled="true"
    app:uxsdk_centerPointType="square"
    app:uxsdk_centerPointColor="@color/green"
    app:uxsdk_gridLinesEnabled="true"
    app:uxsdk_gridLineType="parallel"
    app:uxsdk_gridLineColor="@color/green" />
```

### Java Example
```java
FPVWidget fpvWidget = findViewById(R.id.widget_fpv);
fpvWidget.setCameraSourceNameVisibility(true);
fpvWidget.setCameraNameTextAppearance(R.style.CustomTheme);
fpvWidget.setCameraNameTextColor(getResources().getColor(R.color.green));
fpvWidget.setCameraSourceSideVisibility(true);
fpvWidget.setCameraSideTextAppearance(R.style.CustomTheme);
fpvWidget.setCameraSideTextColor(getResources().getColor(R.color.green));
fpvWidget.setCenterPointEnabled(true);
fpvWidget.getCenterPointView().setType(CenterPointView.CenterPointType.SQUARE);
fpvWidget.getCenterPointView().setColor(getResources().getColor(R.color.green));
fpvWidget.setGridLinesEnabled(true);
fpvWidget.getGridLineView().setType(GridLineView.GridLineType.PARALLEL);
fpvWidget.getGridLineView().setLineColor(getResources().getColor(R.color.green));
```

[[/images/widgets/fpv/customizations.png|FPVWidget]]

### Attributes
<details> 
<summary markdown="span">List of the customizable XML attributes</summary>

* `uxsdk_videoSource` - Set the video source. Choose from three options: "auto", "primary", "secondary". By default, the video source is set to "auto" if it is not specified.
* `uxsdk_sourceCameraNameVisibility` - Shows or hides the video feed source's camera name on the video feed.
* `uxsdk_sourceCameraSideVisibility` - Shows or hides the side (starboard / port) of the camera on the video feed. Only works on aircraft that support multiple gimbals.
* `uxsdk_cameraNameTextAppearance` - Set text appearance of the camera name text view.
* `uxsdk_cameraNameTextSize` - Set the text size of the camera name text view.
* `uxsdk_cameraNameTextColor` - Set the text color for the camera name text view.
* `uxsdk_cameraNameBackgroundDrawable` - Set the background for the camera name text view.
* `uxsdk_cameraSideTextAppearance` - Set text appearance of the camera side text view.
* `uxsdk_cameraSideTextSize` - Set the text size of the camera side text view.
* `uxsdk_cameraSideTextColor` - Set the text color for the camera side text view.
* `uxsdk_cameraSideBackgroundDrawable` - Set the background for the camera side text view.
* `uxsdk_gridLineType` - Set the type of grid line. Choose from three options: "none", "parallel", "parallelDiagonal".
* `uxsdk_gridLineColor` - Set the color of the grid lines.
* `uxsdk_gridLineWidth` - Set the width of the grid lines.
* `uxsdk_gridLineNumber` - Set the number of lines drawn both horizontally and vertically on the screen, including the two border lines.
* `uxsdk_gridLinesEnabled` - Set whether the grid lines are enabled.
* `uxsdk_centerPointType` - Set the type of center point. Choose from eight options: "none", "standard", "cross", "narrowCross", "frame", "frameAndCross", "square", "squareAndCross".
* `uxsdk_centerPointColor` - Set the color of the center point.
* `uxsdk_centerPointEnabled` - Set whether the center point is enabled.
* `uxsdk_interactionEnabled` - Set whether interaction is enabled. This shows or hides the FPVInteractionWidget.
</details>

### FPVWidget APIs
<details> 
<summary markdown="span">List of the fpv customization APIs</summary>

* `public void setVideoSource(@NonNull SettingDefinitions.VideoSource videoSource)` - Set the video source. Choose from three options: AUTO, PRIMARY, SECONDARY. By default, the video source is set to AUTO if it is not specified.
* `@NonNull public SettingDefinitions.VideoSource getVideoSource()` - Get the video source.
* `@NonNull public Flowable<String> getCameraName()` - Get the name of the current camera.
* `public void setCameraSourceNameVisibility(boolean isVisible)` - Shows or hides the video feed source's camera name on the video feed.
* `public boolean isCameraSourceNameVisible()` - Get whether the video feed source's camera name is visible on the video feed.
* `public void setCameraSourceSideVisibility(boolean isVisible)` - Shows or hides the side (starboard / port) of the camera on the video feed. Only works on aircraft that support multiple gimbals.
* `public boolean isCameraSourceNameVisible()` - Get whether the video feed source's camera side is visible on the video feed.
* `public void setCameraNameTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the camera name text view.
* `public void setCameraNameTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the camera name text view.
* `public void setCameraNameTextColor(@ColorInt int color)` - Set the text color for the camera name text view.
* `@Nullable public ColorStateList getCameraNameTextColors()` - Get current text color state list of the camera name text view.
* `@ColorInt public int getCameraNameTextColor()` - Get current text color of the camera name text view.
* `public void setCameraNameTextSize(@Dimension float textSize)` - Set the text size of the camera name text view.
* `@Dimension public float getCameraNameTextSize()` - Get current text size of the camera name text view.
* `public void setCameraNameTextBackground(@Nullable Drawable drawable)` - Set the background for the camera name text view.
* `@Nullable public Drawable getCameraNameTextBackground()` - Get current background of the camera name text view.
* `public void setCameraSideTextAppearance(@StyleRes int textAppearance)` - Set text appearance of the camera side text view.
* `public void setCameraSideTextColor(@NonNull ColorStateList colorStateList)` - Set text color state list for the camera side text view.
* `public void setCameraSideTextColor(@ColorInt int color)` - Set the text color for the camera side text view.
* `@Nullable public ColorStateList getCameraSideTextColors()` - Get current text color state list of the camera side text view.
* `@ColorInt public int getCameraSideTextColor()` - Get current text color of the camera side text view.
* `public void setCameraSideTextSize(@Dimension float textSize)` - Set the text size of the camera side text view.
* `@Dimension public float getCameraSideTextSize()` - Get current text size of the camera side text view.
* `public void setCameraSideTextBackground(@Nullable Drawable drawable)` - Set the background for the camera side text view.
* `@Nullable public Drawable getCameraSideTextBackground()` - Get current background of the camera side text view.
* `@NonNull public GridLineView getGridLineView()` - Gets the GridLineView so it can be customized. See "GridLineView APIs" section below for the full list of customizations.
* `@NonNull public CenterPointView getCenterPointView()` - Gets the CenterPointView so it can be customized. See "CenterPointView APIs" section below for the full list of customizations.
* `public void setGridLinesEnabled(boolean isGridLinesEnabled)` - Set whether the grid lines are enabled.
* `public boolean isGridLinesEnabled()` - Get whether the grid lines are enabled.
* `public void setCenterPointEnabled(boolean isCenterPointEnabled)` - Set whether the center point is enabled.
* `public boolean isCenterPointEnabled()` - Get whether the center point is enabled.
* `public void setInteractionEnabled(boolean isInteractionEnabled)` - Set whether interaction is enabled. This shows or hides the FPVInteractionWidget.
* `public boolean isInteractionEnabled()` - Get whether interaction is enabled.
</details>

### GridLineView APIs
<details> 
<summary markdown="span">List of the grid line customization APIs</summary>

* `public void setType(@NonNull final GridLineType type)` - Set the type of grid line. Choose from three options: NONE, PARALLEL, PARALLEL_DIAGONAL.
* `@NonNull public GridLineType getType()` - Get the type of grid line.
* `@ColorInt public int getLineColor()` - Get the color of the grid lines.
* `public void setLineColor(@ColorInt int lineColor)` - Set the color of the grid lines.
* `public float getLineWidth()` - Get the width of the grid lines.
* `public void setLineWidth(float lineWidth)` - Set the width of the grid lines.
* `public int getNumberOfLines()` - Get the number of lines drawn both horizontally and vertically on the screen, including the two border lines.
* `public void setNumberOfLines(int numLines)` - Set the number of lines drawn both horizontally and vertically on the screen, including the two border lines.
</details>

### CenterPointView APIs
<details> 
<summary markdown="span">List of the center point customization APIs</summary>

* `public void setType(@NonNull final CenterPointType type)` - Set the type of center point. Choose from eight options: NONE, STANDARD, CROSS, NARROW_CROSS, FRAME, FRAME_AND_CROSS, SQUARE, SQUARE_AND_CROSS.
* `@NonNull public CenterPointType getType()` - Get the type of center point.
* `public void setColor(@ColorInt int color)` - Set the color of the center point.
* `@ColorInt public int getColor()` - Get the color of the center point.
* `public void setImageForType(@NonNull CenterPointType type, @DrawableRes int drawableId)` - Sets a new drawable to display when the center point is set to the given type.
</details>