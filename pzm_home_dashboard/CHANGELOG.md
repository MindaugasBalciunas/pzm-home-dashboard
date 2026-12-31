# Changelog

All notable changes to the **PZM Home Dashboard** add-on are listed here.
The format follows Home Assistant's convention: the newest release comes first
and version headers match the `version:` field in `config.yaml`.

## 0.3.11

- **The app needs reinstalling** for this one. It now has what the wall panel has:
- App, 3D house: live weather, Power, Sun, Shade and the rain and plane map, with the street around.
- App, Rooms: outside temperature, solar, home and grid on top. Hold a lamp for brightness and colour.
- App: what needs you, by name, on the main page and in Rooms. Away from home it says why it can't check.
- App: a camera that can turn has its saved positions under the full-screen picture.
- App: the weather card shows the coming hours.
- App: Back closes an open window first, then the page.
- Lamp brightness and colour: a change that fails says so, and one made just before closing still counts.

## 0.3.10

- The 3D house is calm: devices are small icons, yellow when on, and room temperatures are just the number. What stands open or alarms keeps its name. Tap the house to see every name for ten seconds; one tap on an icon still switches it, gates and the alarm still ask twice. What is offline shows only with the names.
- On a phone, a dark panel no longer covers half the 3D house when you zoom out.
- Power asks which panels are on PV1 on a phone too; before, only the two buttons were there.
- The kids' lights and temperature go to the room with the beds, the guests' to the room with the sofa, when they are added.
- A large pond or wood at the edge of the street is no longer missing.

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

