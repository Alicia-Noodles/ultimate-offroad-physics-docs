# Drive SwitchbackReach with a friend

Use the same build on both computers. The example supports a listen host. The owning player simulates their truck; the host coordinates shared soil, recovery and trailer constraints.

## Launch the packaged example

Use your packaged project executable in place of YourProject.exe. On the host, run

```text
YourProject.exe -OffroadMap=SwitchbackReach -OffroadHost -Port=7849
```

On the joining computer, replace HOST_ADDRESS with the host's reachable address. For two processes on one computer, use 127.0.0.1.

```text
YourProject.exe -OffroadJoin=HOST_ADDRESS:7849
```

## Try a two-truck recovery

Park the host near the mud and have the joining driver choose a front shackle and connect to the host truck. Reel in gently. Both players should see the same cable origin, target and release. Repeat with a trailer hitched to the truck being recovered. Switch cameras independently on each player.

The packaged four-player SwitchbackReach endurance run covered 30 minutes with a simulated interruption. The newer side-shackle check used a two-player editor session. Recovery and terrain synchronization are separate checks: to assess rut contact, follow the same wheel line through the mud.
