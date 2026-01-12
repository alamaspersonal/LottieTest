# Lottie Animation Test

This project demonstrates the **DAWLab Loading Animation** using the Lottie library.

## How to Run

Because this project loads external JSON data, it must be served through a web server to avoid CORS (Cross-Origin Resource Sharing) browser security restrictions.

### Option 1: Using Python (Simplest)
If you have Python installed, run this command in the project directory:
```bash
python3 -m http.server 8000
```
Then, open your browser and go to: `http://localhost:8000`

### Option 2: Using npx (Node.js)
If you have Node.js installed, you can use the `serve` package:
```bash
npx serve .
```
Then, open your browser as indicated by the command output (usually `http://localhost:3000`).

### Option 3: VS Code "Live Server"
If you use VS Code, you can install the **Live Server** extension, then right-click `index.html` and select **"Open with Live Server"**.

## Files
- `index.html`: The main page with styling and animation logic.
- `DAWLab_loading.json`: The Lottie animation data.
- `lottie.js`: The Lottie web library.
- `dawlab.psd`: Original source design file.
