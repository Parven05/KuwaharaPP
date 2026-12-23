# Architecture

[Back to README](../README.md)

KuwaharaPP uses a camera image effect in Unity's Built-in Render Pipeline. The shader computes a filtered color for every pixel in the rendered camera image.

## Project structure

| Component | Responsibility |
| --- | --- |
| [Subway scene](../Assets/Scenes/Subway_train.unity) | Demonstration scene, camera and adjustable filter UI |
| [KuwaharaController](../Assets/Scripts/KuwaharaController.cs) | Connects slider changes to the filter radius |
| [KuwaharaPostProcess](../Assets/Shaders/KuwaharaPostProcess.cs) | Applies the material to the rendered camera image |
| [KuwaharaFilter](../Assets/Shaders/KuwaharaFilter.shader) | Samples surrounding pixels and selects a region color |
| [CameraMovement](../Assets/Scripts/CameraMovement.cs) | Moves the demo camera and reloads the scene at its endpoint |

## Rendering lifecycle

1. The scene camera renders its normal image.
2. KuwaharaController rounds the slider value through KuwaharaPostProcess.SetRadius.
3. Unity calls OnRenderImage with the source image and destination render texture.
4. The image effect sets the material's radius and calls Graphics.Blit.
5. The filter's fragment shader evaluates four neighboring regions and returns the mean color of the region with the lowest color variance.

When no material is assigned, the effect copies the original image to the destination. The camera movement script provides a repeating demonstration of the filter across the scene.

See [Kuwahara filter](kuwahara-filter.md) for its mathematical implementation and performance.