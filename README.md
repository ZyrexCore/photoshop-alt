# ZYREX STUDIO

A browser-based, layer-oriented image editor rebuilt on Fabric.js 5.

## Run
Open `index.html` in a modern browser or serve the folder with VS Code Live Server. Fabric.js is loaded from cdnjs, so an internet connection is required.

## Current editing foundation
- Object-based canvas with selection, move, scale, rotation and multi-select
- Image import and editable text objects
- Brush and eraser drawing
- Rectangle, ellipse, triangle, line and star shapes
- Layer visibility, selection, reordering, duplication and deletion
- Working File, Edit, Image, Layer, Select and View menu actions
- Undo/redo, JSON project save/open, PNG/JPEG export
- Document sizing, transparent background, zoom and fit-to-screen
- Fill, gradient and document crop controls
- Browser-side AI background removal for selected image objects

## Known limitations
This rebuild establishes a stronger editing engine; it is not Adobe Photoshop feature parity. Marquee/lasso pixel selections, layer masks, blend modes, smart objects, PSD compatibility, advanced crop handles, non-destructive adjustment layers and production-grade color management are not implemented yet. The crop command currently uses numeric crop coordinates rather than a drag-to-crop overlay.

## AI background removal
Uses [@imgly/background-removal](https://www.npmjs.com/package/@imgly/background-removal), loaded on demand. Its AGPL-3.0 license and distribution/network-service obligations must be reviewed before deploying or distributing the project.
