# Liftoff

[Play Liftoff on GitHub Pages](https://djordje3002.github.io/Liftoff-Demo/)

A 27-second flight from the integration hall to low orbit. Follow the transporter out of the hangar, watch the service arms rotate clear and stay with the rocket through booster separation.

![Liftoff miniature, rendered from the 3D scene](overview.jpg)

## Open the miniature

[Open index.html on GitHub](./index.html), click **Download raw file**, then double-click the downloaded file in Finder. Use a browser with WebGL 2 and hardware acceleration enabled. The entire experience runs offline, including the font and the renderer.

Open **Flight plan** to choose Aurora, Cirrus or Kepler. Select **Launch mission** and follow the countdown. Switch between aerial and tracking views as the rocket ascends. Switch between aerial and tracking views as the rocket ascends. In orbit, drag to look around the satellite as its solar panels open.

## Camera and controls

- Drag to orbit. Pinch or scroll to zoom. Use the circular arrow to restore the camera.
- Tap a plus marker to inspect a detail or move to another view.
- Use the bottom navigation or the left and right arrow keys to switch views.
- Toggle the day or night lighting and pause motion from the top toolbar.
- Open the camera to start a slow orbit, enter clean view or select **Save picture** to download a PNG.
- Change the tour speed with the playback multiplier. Select the world name to visit another miniature.
- Press **F** to hide controls for recording. Press **Esc** to return.
- Add a view hash to the file URL to open a particular scene. Available views include `#overview`, `#assembly`, `#rollout`, `#launch-pad`, `#ascent`, `#orbit`.

Built with Three.js and Manrope. The standalone HTML contains third-party license notices.
