# Getting started

[Back to README](../README.md)

## Requirements

- Unity Hub and Unity Editor 6000.2.12f1, matching [ProjectVersion.txt](../ProjectSettings/ProjectVersion.txt).
- Git and network access for restoring Unity packages.
- Use the right Unity build support module when you export a standalone or web build.

Package versions are recorded in [manifest.json](../Packages/manifest.json) and the package lock file. Use the Built-in Render Pipeline included in the project settings.

## Build and run

```powershell
git clone https://github.com/Parven05/KuwaharaPP.git
cd KuwaharaPP
```

1. In Unity Hub, add the local project folder and open it using Unity 6000.2.12f1.
2. Wait for asset import and package restoration to finish.
3. In the Project window, open [Subway_train.unity](../Assets/Scenes/Subway_train.unity).
4. Press **Play** to run the project in the Editor.

To export a build, open **File > Build Profiles**, select the required standalone platform, and check the scene list. Keep **Subway_train** enabled in the scene list. Select **Build**, then choose an output directory.

## First run

The camera moves through a subway scene while a slider changes the Kuwahara filter radius. The slider spans 0–10 and initially uses zero. A smaller radius retains fine detail, while a larger radius smooths broader regions. The effect also works in edit mode when the camera component is enabled.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Editor version mismatch | Use the recorded version to avoid unnecessary asset and package migrations. |
| Missing package or scripts | Allow the Package Manager to restore dependencies and inspect the Console. |
| Blank scene or missing UI | Open the configured scene, enter Play mode and check component references in the Inspector. |

Continue with the [architecture guide](architecture.md).