# ZYREX STUDIO

A dark, animated browser-based image editor prototype.

## Run locally
Open `index.html` in a modern browser, or use VS Code Live Server. No build step is required.

## Working tools
- Import PNG, JPG, WEBP images (multiple files supported, 30 MB per file)
- Transparent canvas with checkerboard preview
- Layer stack with selection, visibility, drag reordering and deletion
- Move layers by dragging them on the canvas
- Add and edit text layers (content, size, color, position, opacity)
- Brush and eraser on paint layers
- Crop the composite by dragging a region and pressing Enter
- Brightness, contrast and saturation adjustments
- Undo / redo (Ctrl/Cmd+Z, Ctrl/Cmd+Shift+Z or Ctrl/Cmd+Y)
- PNG export
- Zoom controls, keyboard shortcuts and responsive layout

## Current limitations
This is an early editor, not a Photoshop replacement yet. PSD import/export, masks, blend modes, advanced selections, shape tools, persistent editable project files and a complete non-destructive adjustment stack are not implemented.

## AI background removal

ZYREX STUDIO uses [@imgly/background-removal](https://www.npmjs.com/package/@imgly/background-removal) for local, in-browser AI background removal. The image itself is processed in the browser; model and runtime assets are downloaded from IMG.LY on first use and cached by the browser.

The library is licensed under **AGPL-3.0**. Review its license and obligations before distributing or operating this project as a network service. The original image is retained as a hidden layer and the transparent result is added as a separate layer.
