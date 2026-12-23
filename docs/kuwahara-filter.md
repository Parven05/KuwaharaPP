# Kuwahara filter

[Back to README](../README.md)

The Kuwahara filter smooths colors inside image regions while preserving boundaries between them. For each pixel, it examines four overlapping neighborhoods and selects the region that has the most consistent colors.

![Kuwahara algorithm explanation](https://github.com/user-attachments/assets/82a5a60e-d143-45fe-a70e-d4aeaff06dde)

## Sampling regions

The [fragment shader](../Assets/Shaders/KuwaharaFilter.shader) divides a radius-r neighborhood into four regions. Each spans r + 1 pixels along both axes, including the original pixel.

| Region | Offset of its first sample |
| --- | --- |
| Top-left | (-r, -r) |
| Top-right | (0, -r) |
| Bottom-left | (-r, 0) |
| Bottom-right | (0, 0) |

The shader converts each pixel offset to UV coordinates using the input texture's texel size. For each region, it accumulates RGB values and their squares.

## Mean and variance

For a region with N = (r + 1)² samples, the shader computes the following values independently for red, green and blue.

```text
mean = sum(color) / N
variance = abs(sum(color²) / N - mean²)
```

It then adds the three color variances to create a single region score. The region with the lowest score provides its mean color as the output pixel.

This approach preserves many edges because regions across strong color boundaries typically have higher variance than regions confined to one surface.

## Filter radius and performance

The component has a default radius of 3, but the demonstration slider starts at zero and sets the active radius on startup. Radius zero preserves the original RGB color. Increasing the radius makes the output smoother and increases the work per pixel.

| Radius | Texture samples per pixel |
| ---: | ---: |
| 0 | 4 |
| 1 | 16 |
| 3 | 64 |
| 5 | 144 |
| 10 | 484 |

The sample count is 4 × (r + 1)² because the shader evaluates all four regions. At high resolutions and larger radii, this repeated sampling can become expensive.

## Current limitations

- The image effect relies on OnRenderImage, which is specific to the Built-in Render Pipeline. A URP or HDRP implementation would require a different integration.
- The square regions use one fixed orientation and may produce block-like artifacts on fine or diagonal details.
- The scene slider uses a 0–10 range, while the material and component Inspector declare 1–10. The public radius setter rounds incoming values without clamping them, so values supplied directly through scripts can exceed the intended filter cost.

## References

- [Kuwahara filter](https://en.wikipedia.org/wiki/Kuwahara_filter)
- [This is the Kuwahara Filter by Acerola](https://youtu.be/LDhN-JK3U9g?si=iRA5ZvlZsjrGa_rb)
- [Edge and Corner Preserving Smoothing for Artistic Imaging](https://www.researchgate.net/publication/221226072_Edge_and_corner_preserving_smoothing_for_artistic_imaging)