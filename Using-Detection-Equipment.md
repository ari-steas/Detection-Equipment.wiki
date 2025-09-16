temporary page, likely for all eternity.

How To Use™:
1. put sensor on grid
1. put aggregator on grid
1. put hud controller block on grid
1. assign aggregator in hud controller block's terminal
1. sit in cockpit and detect stuff

Most control blocks have terminal settings available & semi-useful block descriptions, so make sure and check those out. All DetEq blocks are added to the mod's category automatically.

Use the mod's ingame detection tool to get detailed info on the grid you're looking at. There's also some visualization commands available; the command list can be found under `/de help`.

Different sensor types detect with different methods. They should be fairly self-explanatory, but if you're curious the source code for [the sensors](https://github.com/ari-steas/Detection-Equipment/tree/master/Data/Scripts/DetectionEquipment/Server/Sensors) and [the tracks](https://github.com/ari-steas/Detection-Equipment/tree/master/Data/Scripts/DetectionEquipment/Server/Tracking) is public.

If you want to write a pbscript using this mod, [the pbapi](https://github.com/ari-steas/Detection-Equipment/blob/master/Data/Scripts/DetectionEquipment/Server/PBApi/DetectionPbApi.cs) has instructions and help text included.

