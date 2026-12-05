# Vanishing Point

An iPhone app (Expo / React Native) for finding vanishing points in a street or a room. It draws the horizon from the phone's motion sensors in the live camera view, lets you place up to three vanishing points on it, and then lets you trace perspective lines over the photo.

<table align="center">
  <tr>
    <td><img src="images/editor-lines.jpeg" alt="Editor with lines drawn from VP1, VP2 and VP3 on a building photo" width="120" /></td>
    <td><img src="images/editor-adjust.jpeg" alt="Editor zoomed out to show vanishing points outside the photo" width="120" /></td>
  </tr>
</table>

## Features

- **Live camera:** horizon line from the motion sensors, an on-screen level, and vanishing points (VP1–VP3) that stay locked to the horizon as you tilt the phone.
- **Editor:** draw lines from each vanishing point, change their thickness, style and colour, zoom out to move vanishing points that fall outside the photo, and draw free notes with a brush.
- **Gallery:** saved photos keep their lines and points; you can also open a photo from the camera roll.
- **Perspective guide:** a tab with short explanations and diagrams of the different perspective types, including fisheye.

## Run it

- **Expo SDK:** 58 (Expo Router, React Native 0.88)
- **Device used:** iPhone 17 with **Expo Go** from the App Store (no simulator)
- **Requirements:** Node.js 22.13 or newer, and a free Expo account

1. Clone the repo and install dependencies:

   ```bash
   git clone https://github.com/diegosecor/Vanishing-Point-app-hw10.git
   cd Vanishing-Point-app-hw10
   npm install
   ```

2. Sign in with the same Expo account that is signed in on Expo Go on the phone:

   ```bash
   npx expo login
   ```

3. Start the development server. Tunnel mode works on any network (it reloads a bit slower):

   ```bash
   npx expo start --tunnel
   ```

4. Scan the QR code in the terminal with the iPhone Camera app. It opens the app in Expo Go.

The app asks for camera and motion permissions the first time. It needs both: the camera for the live view and motion sensors for the horizon and the level. Everything you save (photos, lines, points and settings) stays on the phone inside the app.

<!-- TODO (Diego): write 2–3 sentences here, then uncomment the heading.
## Something that surprised me about mobile development
-->
