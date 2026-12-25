<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/art/dark.png">
  <img src="./.github/art/light.png" alt="A winding road marked by chevrons in a mountain valley." width="100%">
</picture>

# SoloRacer

Record a route, set checkpoints and time the next run. SoloRacer is a rally timing app for Android and iOS that keeps trails and split times on the phone.

**Expo SDK 57** · React Native · TypeScript · MapLibre · SQLite

### A first run

1. **Create a trail.** Allow foreground location access and record the route. The first and last points mark the start and finish.
2. **Set checkpoints.** Open the saved trail and add checkpoints along the recorded line.
3. **Arm Drive mode.** Choose the trail before setting off. The app watches the GPS position, speaks checkpoint names and records splits.
4. **Review the result.** Check elapsed time and checkpoint splits. The app also saves average and peak speed.

Use a closed course, an authorized private road or another permitted setting. Set up the phone while stationary and leave it alone while driving.

### What works offline

[SQLite](src/lib/db.ts) stores trails, points, checkpoints, runs and splits locally. The [map style](src/lib/map.ts) comes from an online service, so an uncached map can be unavailable without a connection.

The [timing code](src/app/drive.tsx) checks the distance to the start and finish using a 25 m radius. GPS accuracy and the interval between samples both affect the result.

### Run locally

Use a [native Expo development build](https://docs.expo.dev/guides/local-app-development/) for MapLibre. With Node.js, npm and an Android development environment ready, run the following.

```sh
git clone https://github.com/danielkocis1722-ai/Soloracer.git
cd Soloracer
npm ci
npx expo run:android
```

For iOS, use `npx expo run:ios` on macOS with Xcode. After installing the development build, start Metro with `npm start`. Test location updates on a real device.

### Still on the roadmap

Editable start and finish positions, richer spoken pace notes, post-run ratings, condition notes and optional cloud sync.
