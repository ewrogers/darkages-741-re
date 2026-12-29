# Renderer lifecycle

The renderer is created during normal application startup and released after the pane and asset systems shut down.

## Setup

`render_probe_display_capabilities` runs early. It asks DirectDraw about the current display and rejects unsupported display settings.

Later, `render_video_system_initialize` builds the live renderer:

1. Create and initialize the DirectDraw wrapper.
2. Attach the main 16-bit canvas to the available backbuffer or allocate a memory canvas.
3. Create an output canvas used for conversion or scaling.
4. Build color conversion and software blend tables.
5. Remember the window, logical size, output format, and scale.

The main canvas is where the game draws. The output canvas adapts that result to the selected display path. This keeps most game drawing independent of the final Windows surface format.

## Logical resolution and 2x output

The game's native logical resolution is 640 by 480. Startup keeps those logical dimensions in both display modes.

`render_probe_display_capabilities` accepts 16-bit and 32-bit desktop color. A desktop at least 1280 by 960 selects the 2x mode; a smaller supported desktop selects 1x. The 2x path expands the completed 640 by 480 image to 1280 by 960 by copying each source pixel into a 2 by 2 block.

This is presentation scaling, not a larger game view. Pane geometry, input coordinates, the main canvas, and world rendering remain in the 640 by 480 logical coordinate system. The scaler uses nearest-neighbor copies with no smoothing or filtering.

## Canvas access

A canvas may own memory or wrap a DirectDraw surface. Drawing code calls `render_canvas_begin` before touching pixels and `render_canvas_end` afterward. These calls also lock or unlock a wrapped surface when needed.

Memory canvases use 16-bit pixels and an aligned row pitch. The logical width and row pitch are therefore related, but they are not always the same value.

Subcanvases do not own another pixel buffer. `render_canvas_resolve_backing` walks their parent chain, accumulates each local origin, and resolves the memory buffer or DirectDraw surface that owns the pixels. Clipping follows the same chain. `render_canvas_get_absolute_clip_rect` intersects every local clip rectangle before mapping drawing coordinates into the shared backing.

A canvas can also retain an already decoded render image. `render_canvas_attach_image` copies that image's bounds into the canvas and resolves its backing metadata without allocating a second image. `render_canvas_set_bounds` then keeps clip and dirty regions synchronized when panes move or resize, recreating owned backing only when the active storage mode requires it.

`render_canvas_lock_pixels` hides the backing difference from software drawing. Heap canvases return their stored pointer and pitch. Surface canvases call DirectDraw `Lock` and cache the returned pointer and pitch until `render_canvas_unlock_pixels`. If an unlock reports a lost surface, the client restores it and retries.

The client can also construct a top-down 16-bit `DIBitmap`. Its decoder expands an archive image to RGB555 and copies aligned rows into a GDI DIB section. A smaller shared decoder validates an embedded indexed-image record, allocates a 16-bit pixel buffer, and expands each palette index through the same client color packer. These are conversion boundaries, not the main sprite drawing path.

Many panes and image loaders exchange a shared 0x34-byte pixmap record. It owns the pixel allocation, row stride, rectangle bounds, palette state, and an optional run-length opacity mask. Reset releases both owned allocations. Clone deep-copies both, so pane-local images do not share mutable pixel or mask storage by accident.

The opacity mask groups transparent and nonzero pixels into runs of at most 126. Bit 7 marks transparent runs. A separate helper makes a half-width, half-height RGB16 pixmap by combining each source 2 by 2 block through the renderer's blend tables. This is asset downsampling and is separate from the final 2x presentation scale.

## Redraw and presentation cadence

The root `ScreenPane` starts timer ID `0` during application setup. `render_screen_timer_tick` checks the video-active flag, calls `render_screen_tree_frame` only while that flag is set, then requeues itself for 10 ms after the current `timeGetTime()` value.

Each check walks the screen hierarchy, but drawing remains dirty-region based. A forced redraw or dirty pane-tree entry marks the root screen for presentation. If nothing changed, the client does not send an identical completed canvas to the output backend.

This makes 100 Hz the maximum scheduled redraw-check rate, not a fixed visible frame rate. The timer is requeued after the callback rather than from its previous due time, so a delayed callback shifts the following check instead of producing catch-up redraws.

Only exclusive full-screen mode clears the video-active flag when the window loses activation. Its redraw timer keeps its 10 ms schedule but skips the complete pane-tree draw until activation returns. This also pauses the world pane's draw-owned visual-frame counter, while dispatcher-timed animation continues. The nonexclusive DirectDraw and GDI modes ignore the inactive request and continue their normal dirty-tree work, including while minimized. Reactivation forces a root redraw in every mode. See [Foreground and minimized windows](../application/game-loop.md#foreground-and-minimized-windows) for the timer and network consequences.

## Presenting a frame

`render_present_frame` has two output paths:

- The DirectDraw path copies to the primary surface with `DDBLT_WAIT` or flips an attached backbuffer with `DDFLIP_WAIT`.
- The window DC path converts the canvas for GDI and uses `BitBlt`.

The wait flags allow DirectDraw to block until the operation can complete. The client does not compile a separate monitor refresh rate into this path. The output backend and display can therefore make the visible presentation rate lower than the 10 ms redraw-check cadence.

The output path applies the selected 1x or 2x presentation scale before the frame reaches the window or display surface.

The DirectDraw wrapper owns the display-mode transition. Entering full-screen mode selects exclusive cooperative access, applies the retained width, height, and bit depth, then restores its surfaces. Leaving full-screen mode restores the desktop display mode and normal cooperative level. Its smaller helpers copy between a surface-backed canvas and the primary surface with `Blt` or `BltFast`.

## Why the cursor can flicker

Move the pointer across a still scene. The client first paints over the old cursor with the pixels it saved underneath. It then reads the background at the new position, draws the cursor over that copy and puts the result on screen. A display that shows the intermediate update can briefly show no cursor.

There are two paths to that intermediate image.

- **Mouse input.** `input_translate_win32_message` handles mouse movement, left and right button presses and releases, and the wheel through a shared path. With a root screen present, it calls `render_screen_restore_cursor_background`, `render_screen_update_cursor_bounds` and `render_screen_capture_and_draw_cursor` in order before dispatching the event. Even when the bounds stay the same, the surrounding calls still run. A cursor mode change also restores and redraws around the new selection.
- **Scene redraw.** When the root needs presentation and video is active, `render_screen_tree_frame` calls `render_present_frame` first. It then calls `render_screen_capture_and_draw_cursor` against the new scene. The pointer can stay still throughout this sequence.

Both paths use the same critical section at `ScreenPane +0x264`. This lock keeps the two sequences from interleaving. It gives the display no instruction to show their writes together. Mouse updates can run between the [10 ms redraw checks](#redraw-and-presentation-cadence).

### What the cursor copies

The cursor occupies 32 by 32 logical pixels. At 2x the input path halves the coordinates before placement. The client subtracts the selected image's hotspot, the point that aligns with the pointer, and clips the rectangle to the screen. Clipping at the top or left also advances the source offset within the cursor image.

The root keeps separate canvases for the saved background and the composed cursor. Modes 0 and 2 copy from the DirectDraw primary surface with `Blt` and write back with `BltFast`. Mode 1 reads and writes the window device context with `BitBlt`. Its 2x calls double the coordinates and extents. The saved background therefore depends on what the display path returns. A visible square of incorrect terrain under the cursor is a separate symptom from a momentary disappearance.

The [function reference](../appendix/functions.md) and [rendering evidence](../../analysis/exports/rendering.yaml) record the call sites, canvas fields and mode checks. The call order is confirmed in 7.41. Whether Wine or a particular display driver shows an intermediate image still needs a frame capture.

### Testing a single presentation

The optional [Fix flickering cursor](../appendix/runtime-patches/fix-flickering-cursor.md) patch lets the root redraw present the scene and pointer together. Input still updates the pointer bounds and dispatches each event. If three moves arrive before the next redraw, the renderer draws the cursor once at the latest position.

The main canvas keeps the scene free of cursor pixels. Each presentation starts with a full copy of that scene, so the previous pointer disappears even when the two cursor rectangles overlap. The renderer draws the clipped cursor on the copy before scaling. This costs a full scene copy and can delay visible movement until the next redraw.

## Cleanup

The confirmed shutdown order is:

```text
panes and event objects
        |
        v
image and tile libraries
        |
        v
main canvas and blend helpers
        |
        v
VideoSystem object
        |
        v
DirectDraw surfaces and interface
```

`render_video_system_shutdown` releases the main canvas and software lookup tables. Deleting the `VideoSystem` then runs `render_video_system_dtor`, which releases DirectDraw surfaces, restores the display mode when needed, and releases the DirectDraw interface.

The mapped normal shutdown path does not explicitly delete the conversion canvas or call the separate effect-image-pool destroy helper. The process still reclaims that memory on exit, but these objects should not be treated as explicitly released without more runtime evidence.
