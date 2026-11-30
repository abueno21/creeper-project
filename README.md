# Creeper Project

This project uses p5.js and Teachable Machine to create an interactive Creeper that responds to hand gestures through a webcam. Using a trained image classification model, the Creeper can react to thumbs-up and thumbs-down gestures, allowing users to control its behavior in real time.

This project was developed as a hands-on coding activity to help high-school students explore JavaScript and creative coding. We were able to experiment with the code, customize animations, change colors, add features, and make the project our own to help students do the same.

# Features

Gesture Recognition: Uses a webcam and Teachable Machine to detect thumbs-up and thumbs-down gestures.

Interactive Creeper: The Creeper responds to gestures by moving, exploding, and reforming.

Animations: Includes pixel-style visuals, explosion effects, particles, and background details.

Webcam Integration: Displays a live webcam feed for gesture detection.

Customization: Provides students with a starting point to modify the code, experiment with new ideas, and build their own creative features.

# Technologies Used

p5.js

Teachable Machine

TensorFlow.js

HTML

# Instructions

Create a p5.js project folder containing sketch.js and index.html.

Add the following scripts to your index.html before loading sketch.js:

<script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@3.21.0/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@0.8/dist/teachablemachine-image.min.js"></script>

Place your sketch.js file in the same project folder.

Run the project through a local server or the p5.js editor.

Allow webcam access when prompted so gesture recognition can work.

# Controls

👍 Thumbs Up: Makes the Creeper reform and move.

👎 Thumbs Down: Triggers the Creeper's explosion.

Webcam input is used to detect and respond to gestures.

<img width="436" height="394" alt="Screenshot" src="https://github.com/user-attachments/assets/b74ec420-b22e-4ab9-9d96-ae8c14e7e7f9" />
