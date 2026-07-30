Touchless Engine: Air Gesture Puzzle 
A browser-based 3x3 puzzle game controlled entirely using real-time hand gestures.
Built using MediaPipe Hands, HTML5 Canvas, and Vanilla JavaScript.

Respective Features
Real-time hand tracking using MediaPipe
Pinch gesture detection for grabbing pieces
Smooth grid snapping logic
Ghost reference grid
Completion detection system
Particle celebration animation
Fully browser-based (no installation required)

How This Works
MediaPipe detects hand landmarks from webcam feed.
Distance between thumb tip and index tip determines pinch.
When pinch is detected near a puzzle piece, it attaches.
On release, piece snaps to nearest grid cell.
System checks for correct placement.
When solved, animated celebration is triggered.

Tech Stack
HTML5
CSS3
JavaScript (ES6)
MediaPipe Hands API
Canvas Rendering API

How To Run it
Open the project in a modern browser (Chrome recommended).
Allow webcam access.
Upload any image.
Use a pinch gesture to solve the puzzle.

Can clone the repo instead.

Future Improvements
Multi-hand support
Difficulty levels (4x4, 5x5)
Sound feedback
Gesture-based UI navigation system
