# Site media

Drop demo videos, screenshots, and project photos into this folder, then
update `docs/index.html` to reference them.

## Suggested files

| Filename                | Where it appears in `index.html`         |
| ----------------------- | ---------------------------------------- |
| `demo.mp4`              | Demo section (`#demo`)                   |
| `demo-poster.jpg`       | Video poster frame (before playback)     |
| `imaging-table.jpg`     | Photos grid - "Imaging table" card       |
| `smartphone-rig.jpg`    | Photos grid - "Smartphone rig" card      |
| `pi-rig.jpg`            | Photos grid - "Pi rig" card              |
| `whiteboard-layout.jpg` | Photos grid - "Whiteboard layout" card   |
| `sample-capture.jpg`    | Photos grid - "Sample capture" card      |
| `desktop-app.png`       | Photos grid - "Desktop app" card         |

## How to swap a placeholder for a real photo

In `docs/index.html`, find the placeholder you want to replace, e.g.

```html
<div class="placeholder">
    <div class="icon">&#128247;</div>
    <p class="title">Imaging table</p>
    <p class="hint">The PVC pipe mount + core boxes.</p>
</div>
```

and replace it with:

```html
<img src="media/imaging-table.jpg" alt="Imaging table"
     style="width:100%; height:100%; object-fit:cover;
            border-radius: var(--radius);">
```

The photo grid already enforces a consistent aspect ratio, so images of
different dimensions will still look tidy.

## Demo video snippet

Once `demo.mp4` is in place, replace the demo placeholder with:

```html
<video controls poster="media/demo-poster.jpg"
       style="width:100%; border-radius: var(--radius);">
    <source src="media/demo.mp4" type="video/mp4">
</video>
```

Or embed a YouTube video:

```html
<iframe src="https://www.youtube.com/embed/VIDEO_ID"
        style="width:100%; aspect-ratio:16/9; border:0;
               border-radius: var(--radius);"
        allowfullscreen></iframe>
```
