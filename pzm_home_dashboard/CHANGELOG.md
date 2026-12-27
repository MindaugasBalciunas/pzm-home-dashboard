# Changelog

All notable changes to the **PZM Home Dashboard** add-on are listed here.
The format follows Home Assistant's convention: the newest release comes first
and version headers match the `version:` field in `config.yaml`.

## 0.3.0

- **New: your house in 3D.** On the wall panel, swipe left on the dashboard: outside, ground floor and upper floor follow, and the strip at the bottom leads back. Turn the house with a finger, zoom with two.
- **To do once:** open the 3D house (swipe, or side menu → 3D house) and choose **Load house file…**. Your house stays in your own Home Assistant and is never part of the download. Until then you can look at a sample.
- Place your devices as buttons in the house, and furniture where it stands, with **Arrange**. Lamps answer to one tap; gates, covers, locks and the alarm need a second one.
- The view follows the season and the time of day, or pick them yourself at the top left.
- App (0.3.0): the same 3D house, with controls. It works on your home network or with Tailscale only, never through the public address. Install this version on the phone.
- Lighter on the tablet: while the house is open, the cameras behind it pause and come back when you close it.

## 0.2.90

- Updates install faster: Home Assistant now downloads a ready-built version instead of building it on the box. Nothing changes in the panel or the app, and there is nothing to reinstall on the phone.

## 0.2.89

- App (0.2.40): the camera card and widget arrange nine or more cameras properly. Before, a ninth camera would have taken a whole row for itself. Install this app version before adding another camera.

## 0.2.88

- Cameras widget (app 0.2.39): after a tap on refresh, or an unlock on Wi-Fi, it shows new pictures several times over about a minute instead of once.
- App: with Live off, still pictures refresh every 10 seconds (30 on mobile data) instead of once a minute. Full-screen video no longer competes with stills, and starts with a shorter buffer.
- Still pictures from all cameras are fetched together instead of three at a time.

## 0.2.87

- Wall panel: a camera without video now says "Backyard is offline" instead of "manifestLoadError". If the dashboard itself can't be reached, it says that instead of blaming the camera.

