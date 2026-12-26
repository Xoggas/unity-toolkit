# Universal 3D (Xoggas)

A Unity Hub project template: Unity's built-in **3D URP**, minus the Readme tutorial, plus this toolkit's packages and the libraries they are used with. The 3D counterpart of [Universal 2D (Xoggas)](../com.xoggas.template.universal-2d/README.md).

Built from Unity 6000.6.0f1's `com.unity.template.urp-blank` 17.2.1. Its render pipeline setup is unchanged: `Assets/Settings` has separate PC and Mobile URP assets, each used by the quality level of the same name.

## What's in it

| Package | Version | Source |
|---|---|---|
| Flow (`com.xoggas.flow`) | 1.2.0 | this repository |
| Type Reference (`com.xoggas.type-reference`) | 1.0.0 | this repository |
| VContainer | 1.19.0 | git |
| UniTask | 2.5.11 | git |
| R3 (Unity part) | 1.3.1 | git |
| R3 core, ObservableCollections, ObservableCollections.R3 | 1.3.1 / 3.3.4 / 3.3.4 | NuGet |
| NuGetForUnity | 4.5.0 | git |
| Newtonsoft.Json (`com.unity.nuget.newtonsoft-json`) | 3.2.1 | Unity registry |
| Alchemy | 2.1.1 | git |
| LitMotion | 2.0.2 | git |

The NuGet libraries are already in `Assets/Packages`; keep that folder under version control. `Assets/Scripts/Serialization` has the Newtonsoft converters for R3 and ObservableCollections. Both are the same as in the 2D template, and its [README](../com.xoggas.template.universal-2d/README.md) explains why the libraries are shipped and how to use the converters.

## Install

```powershell
./Templates/pack.ps1 -Template com.xoggas.template.universal-3d -Install
```

Restart Unity Hub, then pick **Universal 3D (Xoggas)** when creating a project. Without `-Install` the script only writes `Templates/dist/com.xoggas.template.universal-3d-<version>.tgz`.

## License

The project settings and assets come from Unity's template and stay under the Unity Companion License (see `LICENSE.md`). The serialization scripts are MIT, like the rest of this repository.
