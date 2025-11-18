# 🤖 AI-Powered Gesture Control

A sophisticated real-time **gesture detection system** that leverages **Computer Vision** and **AI-based hand tracking** to enable seamless hands-free computer interaction. Control your system with simple hand gestures — no keyboard or mouse required!

## ✨ Features

- **Real-time Hand Tracking**: Advanced webcam-based hand detection using MediaPipe
- **Gesture Recognition**: Intelligent finger count detection and gesture mapping
- **System Control**: Execute actions like scrolling, play/pause, tab management, and more
- **Accessibility Enhancement**: Provides hands-free control for improved accessibility
- **Low Latency**: Optimized for real-time performance with minimal delay
- **Cross-Platform**: Works on Windows, macOS, and Linux

## 🛠️ Tech Stack

- **Python** - Core programming language
- **OpenCV** - Computer vision and image processing
- **MediaPipe** - Hand landmark detection and tracking
- **PyAutoGUI** - System automation and control
- **NumPy** - Numerical computations

## 🚀 Quick Start

### Prerequisites

- Python 3.7 or higher
- Webcam/Camera access
- pip package manager

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Kunalchandra007/GestureControl.git
   cd GestureControl
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**
   ```bash
   python main.py
   ```

## 🎮 Gesture Controls

| Gesture | Action | Description |
|---------|--------|-------------|
| ✋ Open Palm (5 fingers) | Play/Pause | Toggle media playback |
| ✌️ Peace Sign (2 fingers) | Scroll Up | Scroll webpage/document up |
| 👇 Point Down (1 finger) | Scroll Down | Scroll webpage/document down |
| 🤟 Three Fingers | New Tab | Open new browser tab |
| 👌 OK Sign (4 fingers) | Close Tab | Close current tab |

## 📁 Project Structure

```
GestureControl/
├── main.py              # Main application entry point
├── gesture_detector.py  # Core gesture detection logic
├── hand_tracker.py      # Hand tracking implementation
├── system_controller.py # System action handlers
├── requirements.txt     # Project dependencies
├── README.md           # Project documentation
└── assets/             # Images and demo files
```

## 🔧 Configuration

You can customize gesture mappings and sensitivity settings in the `config.py` file:

```python
# Gesture sensitivity (0.1 - 1.0)
DETECTION_CONFIDENCE = 0.7

# Custom gesture mappings
GESTURE_ACTIONS = {
    1: "scroll_down",
    2: "scroll_up", 
    3: "new_tab",
    4: "close_tab",
    5: "play_pause"
}
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [MediaPipe](https://mediapipe.dev/) for excellent hand tracking capabilities
- [OpenCV](https://opencv.org/) for computer vision tools
- The open-source community for inspiration and support

## 📧 Contact

For questions or suggestions, feel free to reach out or open an issue on GitHub.

---

⭐ **Star this repository if you found it helpful!**


