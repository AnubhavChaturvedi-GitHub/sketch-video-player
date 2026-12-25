<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/banner-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/banner-light-phone.svg">
  <img alt="Sketch Video Player: A photo that draws itself. An unfinished experiment: find the lines in a photo, then draw them one after the other." src=".github/readme/banner-light.svg" width="100%">
</picture>

<img alt="Experiment" src=".github/readme/pill-experiment.svg" height="26"> <img alt="React" src=".github/readme/pill-react.svg" height="26"> <img alt="Canvas" src=".github/readme/pill-canvas.svg" height="26"> <img alt="Not finished" src=".github/readme/pill-not-finished.svg" height="26">

> **This one is not finished.** The code that finds the lines is here, but when you press Generate, the player stops with an error, and the server does nothing yet. If you want photos that draw themselves today, use [Sketch2Motion](https://github.com/AnubhavChaturvedi-GitHub/Sketch2Motion).

## The idea

<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/how-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/how-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/how-light-phone.svg">
  <img alt="How it works: 1. A photo: You choose 5 to 20 pictures. 2. Lines: Where bright meets dark, there is a line. 3. An order: From each point it goes to the nearest next one. 4. Draw: A canvas draws the points in that order." src=".github/readme/how-light.svg" width="100%">
</picture>

The part worth reading is `processEdgeDetection` in `frontend/src/components/AdvancedVideoPlayer.jsx`. Finding lines needs no AI: compare each point with its neighbours, and keep the places where the brightness jumps.

## Look at it

```bash
git clone https://github.com/AnubhavChaturvedi-GitHub/sketch-video-player.git
cd sketch-video-player/frontend && npm install --legacy-peer-deps
npm install ajv@8 --legacy-peer-deps && npm start
```

## What is missing

- **The player does not start.** After Generate the page shows an error, because `AdvancedVideoPlayer.jsx` uses `completeAnimation` before it exists (lines 207 and 547). This is the first thing to repair.
- **Generate** itself only waits two seconds. Nothing is made on the server.
- The order of the points is found by comparing all with all. A photo with much detail takes very long.
- Your narration text goes to a speech service on the internet (StreamElements).
- The page still loads the usage tracking (PostHog) of the app builder it was started with. Remove the script in `frontend/public/index.html` before you put it online.

Started with the [Emergent](https://emergent.sh) app builder, with [shadcn/ui](https://ui.shadcn.com) parts (MIT). There is no licence file yet.

---

<sub>The disc on top is a row of still drawings and one line of CSS. <a href="https://github.com/AnubhavChaturvedi-GitHub">See how it moves</a>. Made by Anubhav Chaturvedi in Bengaluru, India · <a href="https://www.youtube.com/@NetHyTech">YouTube</a> · <a href="https://www.linkedin.com/in/anubhav-chaturvedi-/">LinkedIn</a></sub>
