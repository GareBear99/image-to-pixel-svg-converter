# image-to-pixel-svg-converter

Documentation
Overview. The Pixel SVG Engine converts raster images into scalable SVG artwork using a deterministic rendering pipeline. Instead of tracing curves, it represents an image as optimized rectangular primitives while preserving a pixel-art appearance.

Pipeline
Input Image
    ↓
Block Averaging
    ↓
Median-Cut Palette Reduction (optional)
    ↓
Dithering (optional)
    ↓
Run-Length Encoding
    ↓
Optimized SVG Output
1. Block Averaging
Images are sampled into square blocks. For each block, the average RGBA value is computed.

R = ΣR / N
G = ΣG / N
B = ΣB / N
A = ΣA / N
Complexity: O(W × H)

2. Median-Cut Quantization
Optional palette reduction recursively partitions RGB space along the longest axis until the requested palette size is reached.

Complexity: O(n log n)

3. Dithering
None – nearest palette colour only.
Floyd–Steinberg – error diffusion for smoother gradients.
Bayer 4×4 / 8×8 – ordered dithering for classic retro textures.
4. Run-Length Encoding
Adjacent blocks of identical colour are merged into larger rectangles to reduce SVG size.

5. SVG Generation
Each merged run becomes an SVG <rect>. Rendering uses shape-rendering="crispEdges" for pixel-perfect scaling.

Performance
Stage	Complexity
Block Averaging	O(W×H)
Palette Reduction	O(n log n)
Dithering	O(W×H)
Run-Length Encoding	O(W×H)
SVG Generation	O(R)
Advantages
100% client-side
No uploads
Infinite scaling
Deterministic output
Optimized rectangle merging
Limitations
Not a Bézier vector tracer.
Optimized for pixel graphics.
Large photographs can still produce large SVGs.
