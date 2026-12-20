# ASCIIcam - Turn Your Camera into ASCII Art

**English** · [Türkçe](README.tr.md)

An interactive web app that converts your live camera feed into ASCII characters.

## 🚀 Getting Started

1. Open `index.html` in a web browser
2. Allow camera access
3. Done! You'll see a live ASCII video feed

## 🎮 Controls

### Panel Controls
- **Brightness**: Adjust video brightness (-50 to +50, default: -30)
- **Text Color**: Pick the color of the ASCII characters (default: green #00ff00)
- **Background**: Change the background color (default: black #000000)
- **Export**: Save the current ASCII frame as .txt, .jpg or .png
- **Photo**: Freeze the current frame for 2 seconds, then return to the live feed

### Keyboard Shortcuts
- **SPACE** - Take a photo
- **S** - Save as .txt
- **R** - Reset brightness to 0

## ✨ Features

✅ **Live Camera Feed** - Real-time ASCII conversion
✅ **Mirror Effect** - The camera image is flipped horizontally
✅ **Adjustable Brightness** - Tune the video contrast
✅ **Custom Colors** - Text and background colors (default: green text, black background)
✅ **Photo Capture** - Freeze a single frame
✅ **Multi-Format Export** - Save as TXT, JPG or PNG
✅ **Auto-Fit Resolution** - The number of characters adapts to the window size
✅ **Responsive Design** - Works on all devices

## 📋 Requirements

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A working webcam/camera
- An HTTPS connection (or localhost)

## 🔒 Privacy

- All processing happens in your browser
- No data is sent to a server
- Only you control your camera

## 💡 Tips

1. **For best results**: Use it in a well-lit room
2. **More detail**: Make the window larger; the character grid scales with it
3. **Experiment with brightness**: Increase it for shadowy areas
4. **Saving a frame**: Press SPACE to freeze it, then export it as an image

## 🛠️ Developer Notes

- **ASCII characters**: ` .,;:=|!/+*#%@` followed by `a–z` and `A–Z`, ordered from light to dark (`ASCII_CHARS` in `ascii.js`)
- **Default brightness**: -30 (darker look)
- **Default text color**: Green (#00ff00)
- **Default background**: Black (#000000)
- **Mirror effect**: Done by flipping the canvas horizontally
- **Character grid**: Recalculated from the container size on load and on window resize
- **Responsive design**: Uses a flex layout
- **Aspect ratio**: The camera feed's aspect ratio is preserved
- **Works in all modern browsers**

---

Happy ASCII-ing! 🎨
