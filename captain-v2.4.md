# captain
[`2.4/captain.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept) is an API for doing basic 2D graphics.

This file is only supported on Windows, MacOS, and x86_64-ELF GNU-Linux.

### Overview
#### Smallest App
This app creates an empty window with no title.
```
import captain

func main {
    captStart()
}
```
#### Example App
This app loads a texture `sprite.png` and draws it where the mouse cursor is.
```
pragma compiler_version '2.4'

import where
import basics
import captain

struct GlobalApplicationData (
    sprite CaptTexture,
    target_x float,
    target_y float
)
globals GlobalApplicationData

func main {
    // Configure Window
    captAlwaysOnTop(true)
    
    // Hook Callbacks
    captOnSetup(func &onSetup)
    captOnExit(func &onExit)
    captOnStep(func &onStep)
    captOnDraw(func &onDraw)
    
    // Start main application loop
    captStart('My Window Title', 640, 480, /*fullscreen*/ false)
}

func onSetup {
    // (Called before first iteration of main application loop)

    // Load texture from "sprite.png" in the current directory
    // NOTE!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

    // For small pixel art,     using 'captTexture(filename, false)' is better
    // For large non-pixel art, using 'captTexture(filename, true) ' is better
    // We'll assume 'sprite.png' is pixel art, so we'll disable smooth blending with 'false'

    globals.sprite = captTexture(where() + "sprite.png", /*true == smooth blending, false == nearest pixel*/ false)
    
    // Show an error message if the texture couldn't be loaded
    unless globals.sprite.isValid() {
        printf("ERROR: Failed to load '%Ssprite.png'\n", where())
    }

    // Change the view to a custom view if desired
    // The most common is 'captCustomViewBasedOnHeight', which will
    // have a fixed amount of units represent the height of the view
    // and a variable number of units represent the width of the view.
    // So
    //    captViewWidth()  == 480.0f * aspect_ratio
    //    captViewHeight() == 480.0f
    captCustomViewBasedOnHeight(480.0f)

    // NOTE: 'captDefaultView()' is the same as
    // 'captCustomViewBasedOnHeight(480.0f)' when using '2.4/captain.adept'.
    // Other options include:
    // - captCustomView(width, height)

    // If no custom view is set, then captDefaultView() will be used.
    // The view can be changed even after `onSetup`.
}

func onExit {
    // Called when main application loop exits
    globals.sprite.destroy()
}

func onStep {
    // (Called once per frame before rendering)

    // Set globals.target_x and globals.target_y to the mouse position (in view coords)
    // We will use these values later inside `onDraw`
    captMouseViewPosition(&globals.target_x, &globals.target_y)

    // Don't allow globals.target_x and globals.target_y to be outside the window
    globals.target_x = clamp(globals.target_x, 0.0f, captViewWidth() as float)
    globals.target_y = clamp(globals.target_y, 0.0f, captViewHeight() as float)
}

func onDraw {
    // Called once per frame to draw graphics
    center_x float = globals.target_x
    center_y float = globals.target_y
    width float = 256.0f
    height float = 256.0f
    captDrawTexture(globals.sprite, center_x - width / 2.0f, center_y - height / 2.0f, width, height)
}
```

### Functions
- `func captPrepare() successful`

  Initializes the captain API.
  
  Invoking this is optional, since other setup-related procedures for captain will automatically take care of it.
  
  De-initialization of the API is handled automatically inside of `captStart`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L43-L66)

- `func captStart(in fullscreen bool = false) void`

  Starts captain by initializing the window.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L68-L71)

- `func captStart(in title *ubyte = '', in fullscreen bool = false) void`

  Starts captain by initializing the window.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L73-L76)

- `func captStart(in title *ubyte, in width, height int, in fullscreen bool)`

  Starts captain by initializing the window.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L84-L187)

- `func captEnsurePrepared() void`

  Ensures the captain API is initialized.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L78-L82)

- `func captDefaultView() void`

  Sets the view to the default view. The default view is a view with a height of `480.0f` units.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L189-L191)

- `func captViewWidth() float`

  Returns the width (in units) of the current view.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L221-L223)

- `func captViewHeight() float`

  Returns the height (in units) of the current view.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L225-L227)

- `func captFrameWidth() int`

  Returns the width (in pixels) of the window.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L229-L233)

- `func captFrameHeight() int`

  Returns the height (in pixels) of the window.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L235-L239)

- `func captCustomView(width, height float) void`

  Sets the view to a custom view that has a fixed width and height.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L241-L247)

- `func captCustomViewBasedOnHeight(height float) void`

  Sets the view to a custom view that has a fixed height and variable width.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L249-L255)

- `func captMouseFramePosition(out x, y *float) void`

  Sets `x` and `y` to the current mouse position (in pixels).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L257-L261)

- `func captMouseFramePosition(out x, y *double) void`

  Sets `x` and `y` to the current mouse position (in pixels).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L257-L261)

- `func captMouseViewPosition(out x, y *float) void`

  Sets `x` and `y` to the current mouse position (in units) with respect to the current view.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L267-L271)

- `func captResizable(resizable bool) void`

  Sets whether the window will be resizable. Must be done before `captStart`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L273-L276)

- `func captAlwaysOnTop(always_on_top bool) void`

  Sets whether the window will be always be on top. Must be done before `captStart`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L278-L281)

- `func captMultisample(multisample_rate int) void`

  Sets the target multisample rate of the window. Must be done before `captStart`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L283-L286)

- `func captHideCursor(hide bool) void`

  Hides the mouse cursor. Cannot be done before `captStart`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L288-L291)

- `func captOnSetup(in on_setup_func func() void) void`

  Sets the on-setup function for the app.
  
  The on-setup function will be called before the any other callbacks. It should be used for loading textures and other operations that require captain to be running. Resources allocated in the on-setup function that need to be destroyed should be destroyed in the on-exit function.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L293-L296)

- `func captOnExit(in on_exit_func func() void) void`

  Sets the on-exit function for the app.
  
  The on-exit function will be the last callback invoked. It should be used to destroy resources that need to be destroyed before captain exits.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L298-L301)

- `func captOnDraw(in on_draw_func func() void) void`

  Sets the on-draw function for the app.
  
  The on-draw function will be called each frame after the on-step function. It should be used to draw textures and other drawables.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L303-L306)

- `func captOnStep(in on_step_func func() void) void`

  Sets the on-step function for the app.
  
  The on-step function will be called each frame before the on-draw function. It should be used to perform app logic.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L308-L312)

- `func captOnStep(in on_step_func func() void, in step_fps uint) void`

  Sets the on-step function for the app.
  
  The on-step function will be called each frame (`step_fps` times a second) before the on-draw function. It should be used to perform app logic. If `step_fps` is zero, then the step fps will be practically unbounded.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L314-L318)

- `func captOnClick(in on_click_func func(float, float, int) void, use_mouse_view_coords bool) void`

  Sets the on-click function for the app.
  
  The on-click function will be called when a mouse button is clicked. The first two parameters of the callback are the `x` and `y` of the mouse click. The third parameter of the callback is which mouse button was pressed (1 is left, 2 is right, 3 is middle, etc.). If `use_mouse_view_coords` is `true`, then the mouse coordinates supplied to the callback will be in view coords (units) instead of frame coords (pixels).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L320-L324)

- `func captOnRelease(in on_release_func func(float, float, int) void, use_mouse_view_coords bool) void`

  Sets the on-release function for the app.
  
  The on-release function will be called when a mouse button is released. The first two parameters of the callback are the `x` and `y` of the mouse. The third parameter of the callback is which mouse button was released (1 is left, 2 is right, 3 is middle, etc.). If `use_mouse_view_coords` is `true`, then the mouse coordinates supplied to the callback will be in view coords (units) instead of frame coords (pixels).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept#L326-L330)

- `func captOnKey(in on_key_func func(int, int, int, int) void) void`
- `func captOnChar(in on_char_func func(uint) void) void`
- `func captOnScroll(in on_scroll_func func(float, float) void) void`
- `func captClearColor(in color CaptColor) void`
- `func captDrawOpacity(in value float) void`
- `func captKeyHeld(key int) bool`
- `func alias captRandomize() => randomize`
- `func alias captRandom() => normalizedRandom`

### Structs
```
struct CaptColor (r, g, b, a float)
```
- `func captColor(r, g, b float, a float = 1.0f) CaptColor`
- `func captColor(r, g, b int, a int = 255) CaptColor`

```
struct CaptTexture (id uint)
```
- `func captTexture(filename String, approximate bool = true) CaptTexture`
- `func captTexture(filename *ubyte, approximate bool = true) CaptTexture`
- `func destroy(this *CaptTexture) void`
- `func isValid(this *CaptTexture) bool`
- `func invalidate(this *CaptTexture) void`
- `func load(this *CaptTexture, filename *ubyte, approximate bool = true) void`
- `func load(this *CaptTexture, filename String, approximate bool = true) void`
- `func captBindTexture(texture POD CaptTexture) void`
- `func captDrawTexture(texture POD CaptTexture, in x, y, w, h float) void`
- `func captDrawTextureUsingModel(model POD CaptModel, texture POD CaptTexture, in x, y float) void`
- `func captDrawTextureUsingModelAndTransformation(model POD CaptModel, texture POD CaptTexture, transformation Matrix4f) void`

```
struct CaptModel (vao, vertices_vbo, uvs_vbo, texture_id GLuint, triangle_count int)
```
- `func create(this *CaptModel, points *float, points_length usize, uvs *float, uvs_length usize) void`
- `func destroy(this *CaptModel) void`
- `func draw(this *CaptModel) void`
- `func captModel(points <float> List, uvs <float> List) CaptModel`
- `func captModel(in w, h float, in x_flip, y_flip bool = false) CaptModel`

```
struct CaptShader (program, vertex, fragment GLuint)
```
- `func create(this *CaptShader, vertex_code, fragment_code String) void`
- `func destroy(this *CaptShader) void`
- `func use(this *CaptShader) void`
- `func getUniformLocation(this *CaptShader, name *ubyte) GLint`
- `func uploadFloat(this *CaptShader, location GLint, value float) void`
- `func uploadMatrix4f(this *CaptShader, location GLint, matrix *Matrix4f) void`
- `func uploadMatrix4f(this *CaptShader, location GLint, matrix Matrix4f) void`
- `func captShader(vertex_shader_code, fragment_shader_code String) CaptShader`
