# 3D Hand Manipulator

A real-time 3D object manipulation system using hand gesture recognition powered by MediaPipe and THREE.js.

## Features

### 🎯 Hand Gestures
- **✋ Open Hand**: Move objects in 3D space
- **✊ Fist**: Grab and control objects
- **👌 Pinch**: Precise resizing
- **☝️ Point**: Rotate objects
- **✌️ Peace**: Color cycling mode
- **🤟 Rock**: Rapid spinning
- **👍 Thumbs Up**: Move objects forward in depth
- **👋 Wave**: Reset all properties

### 🤝 Two-Hand Controls
- **✊✊ Both Fists**: Scale objects by hand distance
- **✊✋ Fist + Open**: Rotate based on hand angle
- **✌️✌️ Both Peace**: Rainbow color mode

### 🎲 3D Objects
- 📦 Cube
- ⚽ Sphere  
- 🥫 Cylinder
- 🔺 Pyramid
- 🍩 Torus
- 🍦 Cone

## Technology Stack
- **THREE.js** - 3D graphics rendering
- **MediaPipe** - Hand tracking and gesture recognition
- **WebRTC** - Camera access
- **HTML5 Canvas** - Hand skeleton visualization

## Getting Started

1. Clone the repository:
```bash
git clone https://github.com/Amitk003/3D_Manipulator.git
```

2. Open `index.html` in a modern web browser

3. Allow camera permissions when prompted

4. Show your hands to the camera and try different gestures!

## Requirements
- Modern web browser with WebRTC support
- Camera access
- HTTPS connection (for camera access in production)

## Controls
- Use hand gestures to manipulate 3D objects
- Click shape buttons to switch between objects
- Real-time hand skeleton overlay shows tracking
- Visual feedback for each gesture type

## Demo
The app provides real-time visual feedback showing:
- Current gesture detection
- Hand skeleton overlay
- Object manipulation in 3D space
- Color and animation effects

Enjoy manipulating 3D objects with your hands! 🚀