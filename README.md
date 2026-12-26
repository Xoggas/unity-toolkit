# Unity Toolkit

Two independent Unity packages and two project templates in one repository. Each package lives in its own folder under `Packages/`, has its own `package.json`, assemblies and version, and neither depends on the other.

| Package | Folder | What it is | Needs |
|---|---|---|---|
| **Flow** (`com.xoggas.flow`) | [`Packages/com.xoggas.flow`](Packages/com.xoggas.flow) | Type-based EventBus with sync and async events, and an async FSM | UniTask, VContainer |
| **Type Reference** (`com.xoggas.type-reference`) | [`Packages/com.xoggas.type-reference`](Packages/com.xoggas.type-reference) | Serializable `System.Type` field with a searchable, filtered Inspector dropdown | nothing |

## Installation

Install only the packages you need. Add them to `Packages/manifest.json` with the `path` query:

```json
"com.xoggas.flow": "https://github.com/Xoggas/unity-toolkit.git?path=/Packages/com.xoggas.flow",
"com.xoggas.type-reference": "https://github.com/Xoggas/unity-toolkit.git?path=/Packages/com.xoggas.type-reference"
```

Flow's dependencies (UniTask, VContainer) are git packages, so Unity can't resolve them from `package.json`: install them in the project first.

## Versions

Each package is tagged separately as `<package>/<version>`, for example `flow/1.2.0`. Pin a package by appending the tag:

```json
"com.xoggas.flow": "https://github.com/Xoggas/unity-toolkit.git?path=/Packages/com.xoggas.flow#flow/1.2.0"
```

## Project templates

Unity Hub templates for Unity 6000.6:

| Template | Folder | Based on |
|---|---|---|
| **Universal 2D (Xoggas)** | [`Templates/com.xoggas.template.universal-2d`](Templates/com.xoggas.template.universal-2d) | Unity's Universal 2D (URP with the 2D Renderer) |
| **Universal 3D (Xoggas)** | [`Templates/com.xoggas.template.universal-3d`](Templates/com.xoggas.template.universal-3d) | Unity's 3D URP |

Each has both packages above plus VContainer, UniTask, R3, ObservableCollections, NuGetForUnity, Newtonsoft.Json, Alchemy and LitMotion, and Newtonsoft converters for R3 and ObservableCollections. Build and install them with:

```powershell
./Templates/pack.ps1 -Install
./Templates/pack.ps1 -Template com.xoggas.template.universal-3d -Install
```

The first command installs the 2D template, the second the 3D one. See each template's README for details.

## History

Flow and Type Reference were merged here from the `Xoggas/flow` and `Xoggas/type-reference` repositories with their commit history.
