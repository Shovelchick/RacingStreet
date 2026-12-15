# Racing Street

Racing Street is an original arcade racing game set in Providence, Rhode Island. Race against the clock through pseudo-3D streets, hit checkpoints to earn more time, and shoot your way past hostile traffic and road hazards.

**Version 0.0.2** — an early prototype. It builds and starts, but it has not been play-tested yet, so expect rough edges.

## Features

- **Pseudo-3D road rendering** in the spirit of classic arcade racers, with curves and hills.
- **Checkpoint time pressure.** Reach each checkpoint before the timer runs out.
- **Road Blasters-style combat.** Shoot interceptors, and watch for mines and turrets.
- **Four stages built from real Providence streets**, generated from OpenStreetMap data:
  - Downcity Sprint
  - College Hill Climb
  - Federal Hill Run
  - Interstate Dash
- **F10 switches graphics** between Procedural (default) and Fancy. Fancy uses bundled AI-generated photographic artwork for the skyline, pavement, vehicles and scenery. Both modes share the simulation, HUD and synthesized audio.

Out Run and Road Blasters are mechanical inspiration only. Racing Street uses none of their art, audio, code or names.

## Requirements

- [.NET 11 SDK](https://dotnet.microsoft.com/download) (the project targets `net11.0` with C# 15)
- A desktop OS supported by MonoGame DesktopGL (OpenGL). Development so far has been on Windows 11; other platforms are untested.
- Internet access only when regenerating stage data (see below).

## Build and run

From the repository root:

```powershell
dotnet build src/RacingStreet.slnx
```

```powershell
dotnet run --project src/RacingStreet
```

The game uses MonoGame 3.8 (DesktopGL), restored through NuGet.

## Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Accelerate | W or Up | A or right trigger |
| Brake | S or Down | B or left trigger |
| Steer | A / D or Left / Right | Left stick or D-pad |
| Fire | Space or Left Ctrl | X |
| Confirm / start | Enter | Start |
| Pause | Esc or P | Start |
| Mute | M | — |
| Toggle Fancy / Procedural | F10 | — |
| Fullscreen | F11 | — |

Gamepad bindings are defined in `src/RacingStreet/RacingGame.cs`.

## Stage data

Stage layouts live in `src/RacingStreet/Data/providence-stages.json`. To regenerate them from current OpenStreetMap data:

```powershell
dotnet run --project src/tools/OsmStageTool
```

The tool downloads major roads for central Providence from the Overpass API, routes through landmark waypoints with Dijkstra's algorithm, and writes the stage polylines with street names, road classes and bridge flags. It caches the download in your temp folder and tries several Overpass servers; public servers are sometimes busy, so a run may need a retry.

### Known limitations

- **Elevation is synthetic.** OpenStreetMap has no elevation data, so hills are generated.
- **One-way rules are ignored** when routing stages.
- **Interstate Dash** currently runs mostly on city streets, with only its final stretch on the Iway, not on I-95.
- If the data file is missing, the game falls back to a built-in track and says so on the title screen.

## License and credits

Copyright © 2026 Shovelchick Games. Distributed under the [Apache 2.0 License](LICENSE).

> Map data © OpenStreetMap contributors, [ODbL 1.0](https://www.openstreetmap.org/copyright).

The stage data derived from OpenStreetMap remains subject to the ODbL and must keep this attribution. See [docs/NOTICES.md](docs/NOTICES.md) for details.
