# Changelog

All notable changes to the **PZM Home Dashboard** add-on are listed here.
The format follows Home Assistant's convention: the newest release comes first
and version headers match the `version:` field in `config.yaml`.

## 0.3.4

- **To do once:** load the new house file (3D house → Menu → Load house file…), or the pillar at the entrance stays.
- **New Rooms page.** Swipe right on the dashboard, or use the marks at the bottom. Every room shows its temperature, its lights and its air conditioner with temperature, mode and fan. The vacuum can be started, paused and sent home; the mower only paused and sent home. At the top, one tap does several things: Inside lights, Outside lights, Air conditioners, Good night (lights and TV) and Leaving home (air conditioners too). Each says what it will turn off, and Undo puts it back. Rooms are worked out from the names; Menu → Arrange rooms moves or hides what landed in the wrong place.
- **One look on every page.** Dashboard, Rooms and 3D house share the same background, buttons, corners, colours and page marks at the bottom. Every page is always there as a small mark, so the cameras stay in view; one tap opens it, and the names show while you touch. The weather has no scroll bar any more; swipe it. Small tiles no longer cut their names.
- **Your devices on the 3D house in one tap.** The house offers it while it is empty; later it is under Menu → Arrange 3D house → Add my devices. Everything goes to its room with the icons you picked, the gates to the fence and the garage, the alarm to its keypad, torches and the street lamp to where they stand. Gates and the alarm still need a second tap. The television's button sits on the television, the vacuum's on the vacuum. Tap one to move or remove it.
- **Just the house.** "Hide controls" in the 3D house puts every button away; you can still turn the house. Tap it to bring them back. **Demo** runs the house through every season and time of day; a tap stops it, and so do 15 minutes.
- **A truer house.** Windows are clear glass with the rooms behind them, and warm only where a light is on. Under the upper floor you see the ground floor, and the terrace is there on both. Soft shadows and lamplight make the rooms easier to read. The free strip under the house is for swiping between pages.
- **The menu is always in reach:** on Rooms, on the 3D house, and on the dashboard when its tile is scrolled away.
- **A clearer menu.** Rooms, 3D house and Refresh on top, changing the dashboard below, backup and settings folded away.
- **The Menu button shows how many things need you.** Tap it to see them: doors, windows and gates open for more than 5 minutes, a glass break, a door, gas or fire sensor that stopped reporting or isn't found in Home Assistant, problems devices report, a robot that stopped, and sensor batteries at 20 % or less. No number means nothing needs you; "?" means the dashboard can't tell right now.
- **A red banner for danger:** gas, fire, smoke, carbon monoxide, a water leak or a triggered alarm shows at once across the top, over the 3D house too. Everything else moves down, so it covers no button. It can't be hidden.
- **Hide what you don't care about.** Hiding an open door lasts until it closes; the next time it counts again.
- Want it readable from across the room? Add it as a tile: ☰ → Add tile → Needs attention.
- **Doors, locks, valves and sirens on tiles need a second tap,** as gates do.
- **Safer layout.** Two screens editing at once no longer overwrite each other, replacing the whole layout can be undone, and an empty one is never saved over yours because it couldn't be loaded.
- **A frozen robot says so.** A mower or vacuum that keeps repeating the same answer for hours shows "No news since" and the day, instead of looking busy.
- **Whole words on small tiles:** the text shrinks a little instead of breaking "Greenhouse" in two.
- **Gates without a sensor** say "Position unknown" instead of "Off", which said nothing about the gate.
- **The dashboard fits a phone browser.** Tiles stand one under the other at a readable size. The wall panel's layout doesn't change.
- **Electricity is readable:** larger words on a dark ground, "In" and "Out" instead of "P1 Imp" and "P1 Exp".
- **Layout changes are safer.** An edit made on bad Wi-Fi goes along with the next save, and the page says so when nothing answers.
- **App: swipe between cameras.** With one camera open, swipe left or right for the next one.
- **App:** month, week and inverter fold away, and Rooms and the 3D house have the app's rounded cards. **Widgets:** one icon style, and camera names on the pictures.
- **Editing the layout is easier.** The menu gets out of the way, and a bar at the bottom has Undo, Snap, Add a tile and Done. Tiles look as they will look, without labels piled on top. Undo takes back every step, a deleted tile too.
- **The tile editor shows the tile** while you change it, and can make a copy.
- **The weather strip grows with its tile,** marks where tomorrow starts, and goes back to now a minute after a swipe.
- **Old readings say so.** Solar, security and tiles show when Home Assistant last answered instead of looking live, and a gate or alarm that gave no answer says it may still have worked.
- **It recovers by itself** after a dropped connection or a page that broke, without a reload by hand. A camera that refuses its password isn't asked again for an hour, so it doesn't get locked.
- **Offline for a while is normal.** Something silent for more than 2 days, such as garden sensors in winter, is listed quietly and doesn't count. Gas, fire and water sensors always do.
- **New app version.** The same Rooms page on the phone, at home or over Tailscale. On the widget every bar says what it is, the graph's text no longer covers the curve, times are 24-hour, and a tap on HOME opens Rooms. Install the update from the app.

## 0.3.3

- **Camera positions for the living room.** The living room camera gets the same preset buttons as TrackMix, with its own positions, such as Living room and Wall. They sit at the bottom left of its picture and stay almost invisible until you tap: the first tap shows them, the second moves the camera. Drag or resize them in edit mode.
- **Refresh moved into the menu.** Pulling the page down no longer refreshes it; use ☰ → Refresh instead.
- **The menu button is now a tile like the others.** It takes a free spot on the first screen, or the top left corner when there is none. In edit mode, hold to move it or drag its corner to resize; a tap still opens the menu.
- The app hasn't changed; there is nothing to reinstall on the phone.

## 0.3.2

- **Open the dashboard by its https name at home and over Tailscale.** List the networks that count as home under `proxy_home_networks` in the add-on's settings, save and restart. They get the sign-in page; everyone else coming through the proxy still only reaches the phone app's read-only part. Nothing changes until you list something.

## 0.3.1

- **After updating, choose a new dashboard password:** Settings → Apps → PZM Home Dashboard → Configuration → `auth_password`, save and restart. The old one was kept as plain text in Home Assistant's settings and is still in earlier backups. The wall tablet and every phone have to sign in again; this happens once at the update in any case.
- **Home Assistant no longer keeps the dashboard password.** At start the add-on turns it into a hash and puts "saved-as-hash:…" in its place. To change it later, type a new one over that and restart.
- If the stored hash is ever lost, nobody can sign in with a password until you set a new one. Opening the dashboard from the Home Assistant sidebar always works.
- Guessing passwords is slower, and a flood of attempts from the internet can't hold up the wall tablet.

## 0.3.0

- **New: your house in 3D.** On the wall panel, swipe left on the dashboard: outside, ground floor and upper floor follow, and the strip at the bottom leads back. Turn the house with a finger, zoom with two.
- **To do once:** open the 3D house (swipe, or side menu → 3D house) and choose **Load house file…**. Your house stays in your own Home Assistant and is never part of the download. Until then you can look at a sample.
- Place your devices as buttons in the house, and furniture where it stands, with **Arrange**. Lamps answer to one tap; gates, covers, locks and the alarm need a second one.
- The view follows the season and the time of day, or pick them yourself at the top left.
- App (0.3.0): the same 3D house, with controls. It works on your home network or with Tailscale only, never through the public address. Install this version on the phone.
- Lighter on the tablet: while the house is open, the cameras behind it pause and come back when you close it.

