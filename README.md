# Switch Keyboard and Classroom App

Two tools for people who cannot use an ordinary keyboard.

## 1. On-screen keyboard

`Accessible_Hybrid_Keyboard_Patched.html` opens in any modern browser. There is nothing to install.

* **Switch Scanning:** press one switch (the Space key) to start. Rows light up one after another. Press to choose a row, then press again when the key you want is lit.
* **Direct Manual Click:** click, tap, or use Tab and Enter on any key.
* **Dwell Hover Click:** rest the pointer on a key to type it.

It also suggests words, reads your text aloud and copies it.

## 2. Classroom app (webcam)

`Unified_Classroom_App.py` uses the webcam. It draws a "Trigger Line" at nose level and follows the student's wrist. When the wrist goes above the line, the app presses the **Space** key once. Lower the hand, or move it out of view, before the next press.

The key press goes to whichever window is in front, so open the keyboard or game first and click it.

To run it, install Python and these packages:

```
pip install opencv-python mediapipe pyautogui
python Unified_Classroom_App.py
```

Press **Q** in the camera window to stop. On a Mac, allow Camera and Accessibility access when asked.

`Unified_Classroom_App.spec` is the PyInstaller file used to build a Mac app from the script.
