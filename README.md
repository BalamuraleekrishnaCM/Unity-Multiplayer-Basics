# Unity Multiplayer Basics

A learning project exploring multiplayer fundamentals in Unity with Mirror networking.

**Status:** Legacy educational prototype. Not a production-ready multiplayer framework.

## Technical overview

- Unity 2020.3.34f1
- C# and Mirror networking (included under `Assets/Mirror`)
- Universal Render Pipeline 10.9.0
- Unity Input System and Cinemachine

## Project structure

| Location | Purpose |
| --- | --- |
| `Assets/Scenes/SampleScene.unity` | Sample scene |
| `Assets/Scripts/MyNetworkManager.cs` | Network manager script |
| `Assets/Scripts/MyNetworkPlayer.cs` | Network player script |
| `Assets/Scripts/PlayerMovement.cs` | Player movement script |
| `Packages/manifest.json` | Unity package dependencies |

## Open the project

1. Clone the repository.
2. Install Unity 2020.3.34f1 through Unity Hub.
3. Add the cloned project and allow Unity to import its packages and assets.
4. Open `Assets/Scenes/SampleScene.unity` and inspect the networking configuration before entering Play mode.

The original editor version is recorded in `ProjectSettings/ProjectVersion.txt`. Compatibility with newer Unity or Mirror versions and current multiplayer runtime behaviour have not been tested.

## Attribution

Third-party packages and assets retain their respective authors' rights and licences. This is a learning repository, not a claim of authorship over those dependencies.

[Developer portfolio](https://balamuraleekrishna.in/) · [Carpevion independent projects](https://github.com/Carpevion)
