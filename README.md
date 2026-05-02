# ASCII Photobooth 📷 📠

A single-page, retro CRT-terminal ASCII art photobooth application. Snap a photo using your webcam or upload an existing image, and convert it instantly into stylized ASCII art!

## 🌟 Features

- **Webcam Support:** Capture photos directly from your browser using your device's camera.
- **Image Upload:** Upload existing images to be converted into ASCII art.
- **Real-Time Terminal Interface:** Immersive retro styling with a CRT flicker effect, scanlines, and a simulated terminal log.
- **Customizable ASCII Settings:**
  - **Resolution Slider:** Adjust the output resolution to get the perfect amount of detail.
  - **Character Sets:** Choose between different character mappings (Dense, Light, or Blocks) to change the shading and aesthetic.
  - **Receipt Mode:** Shrinks the ASCII art to mimic a printout from a receipt printer.
- **Export Option:** Download your created ASCII masterpiece as a `.png` image to share easily.

## 🛠️ Tech Stack

- **HTML5:** Structure and canvas usage.
- **CSS3:** Styling, variables, animations (scanlines and CRT flicker).
- **Vanilla JavaScript:** Core logic, accessing user media (webcam), processing the image data on an HTML5 canvas, mapping pixel luminosity to characters, and handling PNG export. No external frameworks or libraries!

## 🚀 How to Run

Since this is a vanilla HTML/CSS/JS application, there are no build steps or dependencies to install.

1. Clone the repository.
2. Open `index.html` in any modern web browser.
*(Note: Some browsers may require the page to be served over `localhost` or `https` for webcam access to be granted.)*

## 🎨 Aesthetic

The app uses a distinct monochrome green-on-black color scheme inspired by early computer terminals (e.g., phosphor monitors).

Enjoy creating your retro ASCII art!
