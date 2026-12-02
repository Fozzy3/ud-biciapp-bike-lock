<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="BiciApp: Expo mock-up of a smart bike lock app"></p>

A React Native screen design for a bike owner's app, made in December 2021 as coursework at Universidad Distrital. It shows the state of a bike's lock and motion sensor, a map and an event log. All data is hard-coded: there is no device or backend behind it.

> **Status:** finished in 2021. Kept as an archive; not maintained.

## What it does

- Uses a side drawer with three screens: Inicio, Mapa and Registro.
- Inicio shows the owner, the bike, the lock state (closed) and the motion sensor state (on).
- Mapa shows a static map image.
- Registro lists sample events with time stamps: lock on and off, motion sensor on and off, low battery.

## Stack

React Native 0.64 · Expo SDK 43 · React Navigation 6 (drawer)

## Run it

Untested since 2021.

```bash
npm install
npm start          # expo start; then open it in Expo Go
npm run android    # or ios / web
```

## Structure

```
App.js           the three screens, the drawer and the styles
app.json         Expo settings (name, icons, Android package)
assets/          map images, bike state image, icons and fonts
```

## Credits

Carlos Mora.
