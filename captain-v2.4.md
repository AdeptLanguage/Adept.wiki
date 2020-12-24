# captain
[`2.4/captain.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/captain.adept) is an API for doing basic 2D graphics.

This file is only supported on Windows, MacOS, and x86_64-ELF GNU-Linux.

### Overview
```
import basics
import captain

func main {
    // Configure Window
    captAlwaysOnTop(true)
    
    // Hook Callbacks
    captOnSetup(func &onSetup)
    captOnExit(func &onExit)
    captOnDraw(func &onDraw)
    
    // Start main application loop
    captStart('Window Title', 640, 480, false)
}

func onSetup {
    // Called before first iteration of main application loop
}

func onExit {
    // Called when main application loop exits
}

func onDraw {
    // Called once per frame to draw graphics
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
- `func captViewHeight() float`
- `func captFrameWidth() int`
- `func captFrameHeight() int`
- `func captCustomView(width, height float) void`
- `func captCustomViewBasedOnHeight(height float) void`
- `func captMouseFramePosition(out x, y *float) void`
- `func captMouseFramePosition(out x, y *double) void`
- `func captMouseViewPosition(out x, y *float) void`
- `func captResizable(resizable bool) void`
- `func captAlwaysOnTop(always_on_top bool) void`
- `func captMultisample(multisample_rate int) void`
- `func captHideCursor(hide bool) void`
- `func captOnSetup(in on_setup_func func() void) void`
- `func captOnExit(in on_exit_func func() void) void`
- `func captOnDraw(in on_draw_func func() void) void`
- `func captOnStep(in on_step_func func() void) void`
- `func captOnStep(in on_step_func func() void, in step_fps uint) void`
- `func captOnClick(in on_click_func func(float, float, int) void, use_mouse_view_coords bool) void`
- `func captOnRelease(in on_release_func func(float, float, int) void, use_mouse_view_coords bool) void`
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
