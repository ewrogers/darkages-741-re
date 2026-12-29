# Fix flickering cursor

This patch draws the software cursor and the scene together. When the mouse moves, the old pointer stays visible until the frame with the new pointer is ready.

In da-rpc, enable `--fix-cursor` at launch. The option is experimental and off by default. Restart without it to restore the original behavior.

## Why the cursor disappears

The [original drawing order](../../rendering/lifecycle.md#why-the-cursor-can-flicker) gives the display two chances to show a scene without a cursor. Mouse input restores the old background before drawing the new pointer. A scene redraw presents the whole scene before drawing the pointer again. The same lock protects both sequences, but the display can still show the gap between writes.

Skipping the erase alone would leave a trail. Drawing the pointer directly on the main canvas would also leave old cursor pixels wherever panes reuse the previous frame. The patch keeps that canvas clean and gives the root redraw sole responsibility for drawing the visible pointer.

## Target

Use only the 32-bit version 741 `Darkages.exe`, size 3,112,960 bytes, SHA-256 `054A5D6ADC56099C6BFD9D2A58675AFF62DC788B63209A3D906492F5B89E96C6`.

Apply all eight changes together. The preferred image base is `0x00400000`. Each listing starts at offset `000` relative to its own site. The calls and jumps stay within the image, so their relative displacements need no adjustment when Windows relocates the module.

| Site | Static address | RVA | Bytes |
| --- | --- | --- | ---: |
| Mouse input | `0x0048F263` | `0x0008F263` | 5 |
| Root presentation | `0x005541FC` | `0x001541FC` | 25 |
| Image selection | `0x00554371` | `0x00154371` | 5 |
| Show cursor | `0x005543C0` | `0x001543C0` | 5 |
| Composition canvas | `0x005548F2` | `0x001548F2` | 11 |
| Frame composition | `0x00554AA8` | `0x00154AA8` | 188 |
| Background restore | `0x005550C0` | `0x001550C0` | 9 |
| Backbuffer selection | `0x005940A5` | `0x001940A5` | 2 |

The [rendering export](../../../analysis/exports/rendering.yaml) records each complete byte pair under `runtime_patches` with an ID beginning `fix-cursor-`. File offsets there are for reference only. In the listings, `draw_cursor` names the entry at `0x00554990` and `request_redraw` names the patched entry at `0x005550C0`.

## Request a redraw

Replace the entry of `render_screen_restore_cursor_background` at `0x005550C0`. The caller passes the root `ScreenPane` in `ECX`. Setting its dirty byte requests a frame even when the scene is still. The existing hide path already calls this entry when the signed show count falls to zero or below.

```diff
- 000: 55                   | push ebp
- 001: 8B EC                | mov ebp, esp
- 003: 81 EC 54 02 00 00    | sub esp, 0x254
+ 000: C6 81 98 02 00 00 01 | mov byte ptr [ecx+0x298], 1 ; request a root redraw
+ 007: C3                   | ret                         ; leave the displayed frame intact
+ 008: 90                   | nop
```

Redirect the three immediate draws to the same entry. The mouse path at `0x0048F263` keeps the bounds update and normal event dispatch.

```diff
- 000: E8 28 57 0C 00 | call draw_cursor
+ 000: E8 58 5E 0C 00 | call request_redraw ; keep the latest bounds
```

The image selection path at `0x00554371` keeps the new index at `ScreenPane +0x27C`.

```diff
- 000: E8 1A 06 00 00 | call draw_cursor
+ 000: E8 4A 0D 00 00 | call request_redraw ; use the new image on the next frame
```

The show path at `0x005543C0` still calls only when the incremented count is positive.

```diff
- 000: E8 CB 05 00 00 | call draw_cursor
+ 000: E8 FB 0C 00 00 | call request_redraw ; the show count is positive
```

## Keep the scene separate

At `0x005940A5`, let `render_video_system_initialize` take its existing separate allocation path even when DirectDraw supplies a backbuffer. This keeps `VideoSystem +0x34` clear. A flip can then change which surface is visible without taking the clean scene with it.

```diff
- 000: 75 15 | jne attach_backbuffer
+ 000: 90    | nop                   ; fall through to separate allocation
+ 001: 90    | nop
```

At `0x005548F2`, change the size of the scratch canvas that [`render_screen_initialize_cursor`](../functions/rendering.md#fn-render_screen_initialize_cursor-00554740) stores at `ScreenPane +0x258`. The following factory call at `0x005548FD` takes width and height from the stack. Its 7.41 implementation saves the incoming `ECX` but never uses that value, so the two longer pushes fit in the space occupied by the size arguments and video lookup.

```diff
- 000: 6A 20          | push 0x20                    ; height 32
- 002: 6A 20          | push 0x20                    ; width 32
- 004: E8 E5 9E ED FF | call render_get_video_system
- 009: 8B C8          | mov ecx, eax
+ 000: 68 E0 01 00 00 | push 0x1e0                   ; height 480
+ 005: 68 80 02 00 00 | push 0x280                   ; width 640
+ 00A: 90             | nop
```

Only the scratch canvas grows to 640 by 480. The 16 cursor images at `ScreenPane +0x194` remain 32 by 32. A full 16-bit image holds 600 KiB of pixels before any surface padding.

## Present once

At `0x005541FC`, keep the video-active test and the existing critical section at `ScreenPane +0x264`. Inactive video goes straight to the unlock path. Active video clears the dirty byte before composition. Both branches skip the old clear at `0x0055421B` so a retry or another redraw request made during composition survives.

```diff
- 000: 74 0C                | je draw_pointer
- 002: E8 DD A5 ED FF       | call render_get_video_system
- 007: 8B C8                | mov ecx, eax
- 009: E8 C6 00 04 00       | call render_present_frame    ; scene first
- 00E: 8B 8D 50 FF FF FF    | mov ecx, [ebp-0xb0]
- 014: E8 7B 07 00 00       | call draw_cursor             ; cursor second
+ 000: 74 24                | je unlock                    ; inactive video keeps the request
+ 002: 8B 8D 50 FF FF FF    | mov ecx, [ebp-0xb0]
+ 008: C6 81 98 02 00 00 00 | mov byte ptr [ecx+0x298], 0  ; consume the current request
+ 00F: E8 80 07 00 00       | call draw_cursor             ; compose and present
+ 014: EB 10                | jmp unlock                   ; skip the late clear
+ 016: 90                   | nop
+ 017: 90                   | nop
+ 018: 90                   | nop
```

## Compose the frame

Keep the start of [`render_screen_capture_and_draw_cursor`](../functions/rendering.md#fn-render_screen_capture_and_draw_cursor-00554990). It clips the destination at `EBP - 0x24` and the source at `EBP - 0x14`, then checks video activity. For example, with the initial hotspot at `(12, 7)` and the pointer at `(0, 0)`, the first visible source pixel is `(12, 7)`. The remaining 20 by 25 pixels start at the top left of the scene.

Replace the display readback starting at `0x00554AA8`. The new path uses these steps.

1. Copy the first 64 bytes of `VideoSystem` to the stack at `EBP - 0x80`. Save the scene pointer from offset `+0x24` and change only the local copy to point to the scratch canvas.
2. Begin drawing on the scratch canvas and copy the complete scene with transparency disabled.
3. Draw the selected cursor with transparency enabled only if the signed 16-bit show count at `ScreenPane +0x290` is positive, the unsigned index is below 16 and the clipped destination has positive width and height. Otherwise keep the scene alone.
4. End drawing even if either copy returned a negative result. On failure, set the dirty byte and return without presenting the partial frame.
5. On success, call `render_present_frame` once with the local copy. The normal presenter handles 1x or 2x output and DirectDraw or GDI conversion. Both exits return through the original stack check at `0x005550A9`.

```diff
- 000: E8 A3 FE 03 00          | call get_display_mode
- 005: 85 C0                   | test eax, eax
- 007: 74 0E                   | je directdraw
- 009: E8 9A FE 03 00          | call get_display_mode
- 00E: 83 F8 02                | cmp eax, 2
- 011: 0F 85 CD 00 00 00       | jne window_dc
- 017: 8D 45 DC                | lea eax, [ebp-0x24]
- 01A: 50                      | push eax
- 01B: 8D 4D EC                | lea ecx, [ebp-0x14]
- 01E: 51                      | push ecx
- 01F: 8B 95 94 FC FF FF       | mov edx, [ebp-0x36c]
- 025: 8B 82 54 02 00 00       | mov eax, [edx+0x254]         ; saved background
- 02B: 50                      | push eax
- 02C: E8 47 8D EF FF          | call get_directdraw
- 031: 8B C8                   | mov ecx, eax
- 033: E8 40 58 EF FF          | call read_background         ; copy displayed pixels
- 038: 8B 8D 94 FC FF FF       | mov ecx, [ebp-0x36c]
- 03E: 8B 89 58 02 00 00       | mov ecx, [ecx+0x258]
- 044: E8 6F 66 EF FF          | call render_canvas_begin
- 049: 6A 00                   | push 0
- 04B: 6A 00                   | push 0
- 04D: 6A 00                   | push 0
- 04F: 8B 95 94 FC FF FF       | mov edx, [ebp-0x36c]
- 055: 8B 82 54 02 00 00       | mov eax, [edx+0x254]
- 05B: 50                      | push eax
- 05C: 8B 8D 94 FC FF FF       | mov ecx, [ebp-0x36c]
- 062: 8B 89 58 02 00 00       | mov ecx, [ecx+0x258]
- 068: E8 2B D3 EF FF          | call render_blit_canvas      ; background to small canvas
- 06D: 6A 01                   | push 1
- 06F: 6A 00                   | push 0
- 071: 6A 00                   | push 0
- 073: 8B 95 94 FC FF FF       | mov edx, [ebp-0x36c]
- 079: 8B 82 7C 02 00 00       | mov eax, [edx+0x27c]
- 07F: 8B 8D 94 FC FF FF       | mov ecx, [ebp-0x36c]
- 085: 8B 94 81 94 01 00 00    | mov edx, [ecx+eax*4+0x194]
- 08C: 52                      | push edx
- 08D: 8B 85 94 FC FF FF       | mov eax, [ebp-0x36c]
- 093: 8B 88 58 02 00 00       | mov ecx, [eax+0x258]
- 099: E8 FA D2 EF FF          | call render_blit_canvas      ; cursor to small canvas
- 09E: 8B 8D 94 FC FF FF       | mov ecx, [ebp-0x36c]
- 0A4: 8B 89 58 02 00 00       | mov ecx, [ecx+0x258]
- 0AA: E8 59 66 EF FF          | call render_canvas_end
- 0AF: 8B 95 94 FC FF FF       | mov edx, [ebp-0x36c]
- 0B5: 83 BA A0 02 00 00 00    | cmp dword ptr [edx+0x2a0], 0 ; original display-write gate
+ 000: E8 33 9D ED FF          | call render_get_video_system
+ 005: 56                      | push esi
+ 006: 57                      | push edi
+ 007: 89 C6                   | mov esi, eax
+ 009: 8D 7D 80                | lea edi, [ebp-0x80]          ; local VideoSystem prefix
+ 00C: B9 10 00 00 00          | mov ecx, 0x10
+ 011: F3 A5                   | rep movsd                    ; copy 16 dwords
+ 013: 5F                      | pop edi
+ 014: 5E                      | pop esi
+ 015: 8B 95 94 FC FF FF       | mov edx, [ebp-0x36c]
+ 01B: 8B 8A 58 02 00 00       | mov ecx, [edx+0x258]         ; full-size scratch canvas
+ 021: 8B 45 A4                | mov eax, [ebp-0x5c]          ; clean scene
+ 024: 89 4D A4                | mov [ebp-0x5c], ecx          ; change only the local source
+ 027: 89 45 C0                | mov [ebp-0x40], eax          ; save the scene separately
+ 02A: E8 89 66 EF FF          | call render_canvas_begin
+ 02F: 6A 00                   | push 0
+ 031: 6A 00                   | push 0
+ 033: 6A 00                   | push 0
+ 035: FF 75 C0                | push [ebp-0x40]
+ 038: 8B 4D A4                | mov ecx, [ebp-0x5c]
+ 03B: E8 58 D3 EF FF          | call render_blit_canvas      ; copy the whole scene
+ 040: 85 C0                   | test eax, eax
+ 042: 78 48                   | js end_drawing               ; scene copy failed
+ 044: 8B 95 94 FC FF FF       | mov edx, [ebp-0x36c]
+ 04A: 66 83 BA 90 02 00 00 00 | cmp word ptr [edx+0x290], 0  ; signed show count
+ 052: 7E 36                   | jle scene_only
+ 054: 8B 82 7C 02 00 00       | mov eax, [edx+0x27c]
+ 05A: 83 F8 10                | cmp eax, 0x10
+ 05D: 73 2B                   | jae scene_only               ; reject indices outside 0 through 15
+ 05F: 8B 4D DC                | mov ecx, [ebp-0x24]
+ 062: 3B 4D E4                | cmp ecx, [ebp-0x1c]
+ 065: 7D 23                   | jge scene_only               ; empty width
+ 067: 8B 4D E0                | mov ecx, [ebp-0x20]
+ 06A: 3B 4D E8                | cmp ecx, [ebp-0x18]
+ 06D: 7D 1B                   | jge scene_only               ; empty height
+ 06F: 6A 01                   | push 1                       ; enable transparency
+ 071: 8D 4D DC                | lea ecx, [ebp-0x24]          ; clipped destination
+ 074: 51                      | push ecx
+ 075: 8D 4D EC                | lea ecx, [ebp-0x14]          ; clipped source
+ 078: 51                      | push ecx
+ 079: FF B4 82 94 01 00 00    | push [edx+eax*4+0x194]       ; selected cursor canvas
+ 080: 8B 4D A4                | mov ecx, [ebp-0x5c]
+ 083: E8 10 D3 EF FF          | call render_blit_canvas      ; overlay the cursor
+ 088: EB 02                   | jmp end_drawing
+ 08A: 31 C0                   | xor eax, eax                 ; scene alone is valid
+ 08C: 50                      | push eax                     ; preserve the copy result
+ 08D: 8B 4D A4                | mov ecx, [ebp-0x5c]
+ 090: E8 73 66 EF FF          | call render_canvas_end
+ 095: 58                      | pop eax
+ 096: 85 C0                   | test eax, eax
+ 098: 78 0D                   | js retry                     ; skip an incomplete frame
+ 09A: 8D 4D 80                | lea ecx, [ebp-0x80]          ; use the local prefix
+ 09D: E8 86 F7 03 00          | call render_present_frame    ; submit one complete image
+ 0A2: E9 5A 05 00 00          | jmp finish
+ 0A7: 8B 8D 94 FC FF FF       | mov ecx, [ebp-0x36c]
+ 0AD: C6 81 98 02 00 00 01    | mov byte ptr [ecx+0x298], 1  ; request another frame
+ 0B4: E9 48 05 00 00          | jmp finish
+ 0B9: 90                      | nop
+ 0BA: 90                      | nop
+ 0BB: 90                      | nop
```

## Installation and removal

Follow the [safe launcher workflow](safe-launcher.md). Check the fingerprint, start the client suspended and read all eight sites at the loaded module base plus each RVA. Compare every original byte before the first write. Temporarily enable writes, apply and verify each complete replacement, flush the instruction cache and restore the original page protections. Terminate the suspended child on any mismatch or failure. Resume only after the whole set succeeds.

The canvas sizes and backbuffer choice take effect during initialization. Leave the executable on disk unchanged and restart the client to remove the patch.

## Verification and limits

At the title screen, move slowly across detailed artwork, reverse direction quickly and cross all four edges. Stop over animation to exercise scene redraws without mouse input. Compare runs with and without the patch at both scales. Check image changes, hiding and showing the cursor, focus recovery and full-screen transitions. Look separately for a missing pointer, trails, a square of unrelated background pixels and extra pointer delay.

The owner reported that flicker appeared resolved in a Windows 11 ARM guest under Parallels. That test launched the patched client without the RPC DLL. The 246 isolated renderer cases checked call order, clipping, visibility, inactive video, copy failures and redraw requests during presentation. They used simulated surfaces and a substitute presenter. Wine behavior, driver timing and recovery after surface loss still need live testing.

The patch adds a full scene copy per presentation. Pointer movement can wait for the [next redraw check](../../rendering/lifecycle.md#redraw-and-presentation-cadence). The 10 ms timer interval does not bound that delay. The retry covers the two composition copies only. It cannot establish whether the display driver showed the final frame.

The original `ScreenPane +0x2A0` check guarded a separate write to the display. The combined path bypasses that check and uses the show count for visibility. Behavior in states that set this field still needs verification.
