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

The two-player rendered loaded-recovery test retained a trailer and 1,000 kg of cargo, including winch tension and release on both peers. The December 21 impairment fixture at nominal 100 ms RTT and 5% loss measured owner/host p95 disagreement of 13–52 cm for its active remote drivers. A separate headless test with a three-second interruption restored six terrain tiles. Four-driver continuous endurance remains unqualified. For rut contact, follow the same wheel line through the mud. These local-process tests do not establish independent-machine performance.
