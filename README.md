# KuwaharaPP

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)
[![Maintenance: inactive](https://img.shields.io/badge/maintenance-inactive-orange)](#project-status)

A Kuwahara post-processing filter made in Unity using the Built-in Render Pipeline. It smooths image regions while preserving edges to produce a painterly effect.

![Kuwahara filter preview](https://github.com/user-attachments/assets/0cf0fe82-8f27-4e69-b433-668ff8a985ce)

## Features

- Four-region Kuwahara filtering
- Real-time post-processing shader
- Adjustable integer filter radius through a UI slider
- Animated subway demonstration scene

## Getting started

Requires Unity 6000.2.12f1.

1. Clone this repository and open its root folder in Unity Hub.
2. Let Unity restore the project packages and open [Subway_train.unity](Assets/Scenes/Subway_train.unity).
3. Enter Play mode.

Follow the [setup guide](docs/getting-started.md) for detailed instructions.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Unity setup, demo scene and filter controls |
| [Architecture](docs/architecture.md) | Camera, UI, material and shader integration |
| [Kuwahara filter](docs/kuwahara-filter.md) | Algorithm, sampling, performance and limitations |

## Project status

Development and maintenance of this project have ended. The source code and documentation are available for learning and reference. You can also fork the project and improve it under its license.

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).