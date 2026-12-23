# Bellgarden

A firefly finds a melody on the way home. Lift the second flower and the flight climbs with the tune.

![A firefly plays four glowing flowers against a violet lake at dusk](preview.gif)

[Watch with stereo sound](demo.mp4) · [Fourth note](example.png) · [中文](README.zh-CN.md) · [Prompt pair](prompts.md)

### Play both melodies

1. Download [index.html](index.html) using **Download raw file**. Open the saved file in a modern browser, even offline.
2. Tap **Sound**. Choose **Low bloom** or **High bloom** to pause at the second touch. Drag the slider to the start and press **Play**. Tap the film to pause. At the end press **Replay**.
3. Follow the light from left to right. The second bell changes from G5 to D6. **Save PNG** captures the displayed frame. **Path kit** saves the chosen route.

The silent loop above is a preview. The film is the low route at 1408 × 768, 24 fps, 124 frames with a 32 kHz stereo score. All art, movement and music are made here with Canvas and Web Audio. No model or API runs in this page.

### Try the point path

[DragAV](https://huggingface.co/guangzhaoli/DragAV) is a point-trajectory adapter for MiniMax-H3 FL2VA. This is a hand-authored input study. Unpack **bell_low.zip** or **bell_high.zip** separately. Each follows the [author's data layout](https://github.com/guangzhaoli/DragAV/blob/main/dragav/data.py).

| File | Contents |
| --- | --- |
| cases.jsonl | One id and caption |
| frames/{id}.png | First frame at 704 × 384 |
| tracks/{id}.npz | tracks_xy float32 [124,1,2], valid bool [124,1], color_ids int32 [1] |

Coordinates in pixels start at the upper left. The single point is the firefly, valid throughout, color id 0. We checked the ZIPs, image dimensions and NumPy arrays locally. We have not tested model inference. For optional GPU work, follow the [upstream setup and licenses](https://github.com/guangzhaoli/DragAV) separately. The note timings are a local arrangement. The adapter may interpret the movement and sound differently.

### Make a cover

Open the [Teruns thumbnail editor](https://teruns.com/youtube-thumbnail?utm_source=github&utm_medium=bellgarden&utm_campaign=ai_thumbnail&utm_content=youtube-thumbnail), add [example.png](example.png) and set the title to GARDEN and BELLS on separate lines. Use FOUR NOTES as the short label. Keep the default layout to leave the firefly visible on the right, then save the PNG. This optional step uses just a still.

[MIT](LICENSE) covers the original work here. No upstream weights, code or media are bundled.
