# Changelog

All notable changes to the **PZM Home Dashboard** add-on are listed here.
The format follows Home Assistant's convention: the newest release comes first
and version headers match the `version:` field in `config.yaml`.

## 0.3.9

The 3D house shows what is going on around it. A bar below the outside view has five buttons:

- **Live**: the real sun, light and shadows for this hour, clouds, rain, snow and fog. White ground only when there is snow. Tap the temperature for the forecast, or to hide rain and snow.
- **Power**: solar, house and grid as moving lines: a cable from each roof side to the inverter in the garage, and from the main switch to the house and, under the ground, to the street. Also each roof side with its panels. Tell it once which panels are on PV1 and every panel shows its watts, as an estimate.
- **Sun**: drag through the day, or press play, and see the sun's path and where the shadows fall. Which way the house faces is taken from the map; you can correct it under Sun.
- **Shade**: how much sun each solar panel gets today, in June, in March or September and in December, and what your trees take. Move the slider and the numbers on the roof show that hour.
- **Windows** are clear glass everywhere: from outside you see into the rooms, by day and with the lamps off too. They all have the same colour, lamps on or off.
- **Zooming** goes at one even speed, from the house over the street to the map and back. From above, the street lies on real map images.
- **Your street** has gardens now, in every season. Houses, roads, ponds, pools, woods and fences are real, as far as OpenStreetMap has them. The neighbours are plain houses: how they look in detail isn't known, and most heights are guesses. Lawns, drives, garden trees and bushes are made up. Trees and bushes don't count in the shade of your panels; the houses do.
- **Radar**: rain of the last two hours and planes around home. Zooming out goes over your street, with the neighbours' houses, and then to the map; zooming in leads back.

Weather is from Open-Meteo, maps and houses from OpenStreetMap, rain from RainViewer and planes from adsb.lol. The radar, map and plane services get your position rounded to about 10 km, never the address; Open-Meteo gets it to about 1 km, as before. For the neighbours' houses OpenStreetMap is asked about once a month (again sooner if it didn't answer) for a rounded area of 2 × 2 km, and for the map images of the same area when you first look at it from above. Those are kept for as long as OpenStreetMap says, at least a week.

## 0.3.8

- **The app needs reinstalling** for this one.
- App: Rooms scrolls and the 3D house turns however quickly you swipe. The dashboard hidden behind
  them was taking quick swipes away.
- App: the dashboard no longer keeps drawing behind Rooms, the 3D house or a full-screen camera.

## 0.3.7

- **App: Rooms no longer gets stuck when the thumb starts at the bottom.** A swipe that began on the page buttons did nothing, across the whole width of the screen. It now scrolls the page, and a sideways swipe there still changes pages. The same in a phone's browser.

## 0.3.6

- **App: the flash when a camera opens or you swipe to the next one is gone.** The live picture was stretched over the whole screen for an instant before it took its shape. It now stays covered until it fits, in the camera card too.
- **House widget:** the plain list of inverter readings at the bottom is gone. Today and this month beside last year are number tiles now, with all solar since the panels were installed. Everything the list showed is still in the app.

## 0.3.5

- **App: Rooms scrolls properly.** A thumb that started slightly sideways was taken for a page swipe, so nothing scrolled. On a phone the pages now only scroll; change them with the marks at the bottom. The dashboard and Rooms in a phone's browser do the same. The wall panel still swipes.
- **App: no flicker when swiping between cameras.** The last picture stays until the live one is there, then fades into it.
- **Camera widget:** no names on the pictures any more.

