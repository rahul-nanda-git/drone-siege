# Drone Siege: room-scale AR game

**Created by Rahul Nanda** · Powered by [Nearbuystore.in](https://nearbuystore.in)

© 2026 Rahul Nanda. All rights reserved. See [LICENSE](LICENSE).

Play it here: https://rahul-nanda-git.github.io/drone-siege/

Drone Siege uses your phone's real AR tracking (ARCore through WebXR in Chrome on Android).

1. Tap **Start AR** and move your phone slowly over the floor or a table. When a ring appears, tap to place the power core there.
2. Drones fly in from every direction around your room, including from behind you. Red arrows at the edge of the screen point to drones you can't see, and you can also hear which side a drone appears on.
3. Tap a drone to fire a laser at it. Turn around and walk around the core to defend it.

| Drone | Notes | Points |
|---|---|---|
| Scout (red) | basic | 10 |
| Dart (yellow) | fast, from wave 2 | 15 |
| Tank (orange) | takes 3 hits, from wave 3 | 30 |
| Medic (green) | repairs the core by 1 | 25 |

The core has 5 shields. Each drone that reaches it removes one, and every new wave repairs one. Waves keep getting bigger and faster.

Phones without ARCore, and computers, get **3D mode**: a virtual arena where you drag to look around and tap to shoot.

## Publish to the Play Store

Paste the link above into https://www.pwabuilder.com, choose **Package for stores → Android**, upload `assetlinks.json` to `/.well-known/` in this repository, and upload the `.aab` file to the Play Console. In the Play listing, note that AR mode needs a phone that supports Google Play Services for AR.
