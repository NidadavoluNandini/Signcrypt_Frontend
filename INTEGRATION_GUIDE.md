# SignCrypt Integration Guide

This guide explains how to run your integrated sign language and Morse code recognition system.

## 🚀 Quick Start

### 1. Backend Setup

First, navigate to the backend directory and set up the environment:

```bash
cd backend

# Activate virtual environment (if you have one)
source venv/bin/activate  # On macOS/Linux
# or
venv\Scripts\activate  # On Windows

# Install dependencies
pip install -r requirements.txt
```

### 2. Test the Inference Modules

Before running the full system, test that your inference modules work:

```bash
cd backend
python test_inference.py
```

This will test both sign language and Morse code inference modules.

### 3. Start the Backend Server

```bash
cd backend
python app.py
```

The Flask server will start on `http://localhost:5000`

### 4. Start the Frontend

In a new terminal, navigate to the frontend directory:

```bash
cd frontend

# Install dependencies (if not already done)
npm install

# Start the development server
npm start
```

The React app will start on `http://localhost:3000`

## 🎯 How It Works

### Sign Language Recognition

1. **Frontend**: User clicks "Start Webcam" on the Sign Language page
2. **Frontend**: User clicks "Detect Gesture" to capture an image
3. **Backend**: Image is sent to `/api/sign-language-image` endpoint
4. **Backend**: `sign_language_inference.py` processes the image using MediaPipe and TensorFlow Lite
5. **Backend**: Returns the detected gesture (A-Z) with confidence score
6. **Frontend**: Displays the result and adds it to the text output

### Morse Code Recognition

1. **Frontend**: User clicks "Start Webcam" on the Morse Code page
2. **Frontend**: User clicks "Detect Morse" to capture an image
3. **Backend**: Image is sent to `/api/morse-code-image` endpoint
4. **Backend**: `morse_code_inference.py` processes the image using MediaPipe and TensorFlow Lite
5. **Backend**: Returns the detected Morse element (Dot, Dash, BlankSpace, BackSpace, Next)
6. **Frontend**: Displays the result and builds the Morse code string

## 📁 File Structure

```
backend/
├── app.py                          # Main Flask application
├── sign_language_inference.py      # Sign language inference module
├── morse_code_inference.py         # Morse code inference module
├── test_inference.py               # Test script
├── requirements.txt                # Python dependencies
└── models/                        # ML model files
    ├── sign_language_model_simple.tflite
    ├── morse_model.tflite
    ├── tensorflow_labels_dict.pickle
    └── label_encoder.pkl

frontend/
├── src/
│   ├── pages/
│   │   ├── SignLanguage.js         # Sign language page
│   │   ├── SignLanguage.css
│   │   ├── MorseCode.js           # Morse code page
│   │   └── MorseCode.css
│   └── components/
│       └── Navbar.js              # Updated with new navigation
```

## 🔧 API Endpoints

### Sign Language
- `POST /api/sign-language` - Run sign language inference with webcam
- `POST /api/sign-language-image` - Process image for sign language recognition

### Morse Code
- `POST /api/morse-code` - Run Morse code inference with webcam
- `POST /api/morse-code-image` - Process image for Morse code recognition

## 🎮 Usage Instructions

### Sign Language Recognition
1. Navigate to `/sign-language` in your browser
2. Click "Start Webcam" to enable camera access
3. Position your hands clearly in front of the camera
4. Click "Detect Gesture" to recognize hand signs
5. View detected gestures in the results section
6. Copy or clear the detected text as needed

### Morse Code Recognition
1. Navigate to `/morse-code` in your browser
2. Click "Start Webcam" to enable camera access
3. Use OK gesture for dots (.) and swag gesture for dashes (-)
4. Click "Detect Morse" to recognize hand gestures
5. View detected Morse code in the results section
6. Copy or clear the Morse code as needed

## 🐛 Troubleshooting

### Common Issues

1. **Camera not working**
   - Make sure you've granted camera permissions to your browser
   - Try refreshing the page and allowing camera access again

2. **Backend connection errors**
   - Ensure the Flask server is running on port 5000
   - Check that CORS is properly configured
   - Verify all dependencies are installed

3. **Model loading errors**
   - Ensure all model files are in the `backend/models/` directory
   - Check that the model file paths in the inference modules are correct

4. **No hands detected**
   - Ensure good lighting in your environment
   - Position your hands clearly in front of the camera
   - Make sure your hands are fully visible in the frame

### Testing

Run the test script to verify everything works:

```bash
cd backend
python test_inference.py
```

## 🔄 Development

### Adding New Features

1. **New inference models**: Add new inference modules following the pattern of existing ones
2. **New API endpoints**: Add routes to `app.py` following the existing pattern
3. **New frontend pages**: Create new React components and add routes to `App.js`

### Debugging

- Check browser console for frontend errors
- Check Flask server logs for backend errors
- Use the test script to isolate inference issues

## 📝 Notes

- The system uses TensorFlow Lite models for fast inference
- MediaPipe is used for hand landmark detection
- Images are captured as base64 strings and sent to the backend
- Results include confidence scores for transparency
- The UI provides real-time feedback and error handling

## 🎉 Success!

Once everything is working, you should be able to:
- Navigate between Sign Language and Morse Code pages
- Use your webcam to detect hand gestures
- See real-time results with confidence scores
- Build text from detected gestures
- Copy results to clipboard

Your integrated system is now ready to use! 🚀 