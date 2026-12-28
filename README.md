# Mafia Night

Trust nobody. Not even the robot. Mostly not the robot.

**Play it: https://shineyrbl-byte.github.io/mafia-night/**

![Mafia Night](screenshot.png)

## How to play

Everybody gets a secret role on their own phone. At night the mafia chooses somebody, the doctor protects and the detective looks. By day you talk, blame and vote. Five to twelve players. Not enough friends? Add robots.

## How it works

Your phone only gets what you may know, so looking into the page does not show who the mafia is. The tests check this for every role, and play two hundred games.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `rules.js`, the rooms in `rooms.js` and the screen in `app.js`. `npm run dev` runs the whole game on your computer. The public page uses a small function on Vercel with a Turso database, in the [raja-mantri](https://github.com/shineyrbl-byte/raja-mantri) project.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
