# SecureFace AI

This is a biometric access control system I built for my final year research project. It uses facial recognition and liveness detection to verify users and prevent spoofing attempts (like someone holding up a photo to the camera).

The system is built with Streamlit and uses InsightFace for the core face recognition tasks. It connects to a ChromaDB vector database to store and match face signatures securely.

There are three main parts to the application:
1. **Enrollment**: This is where you register new users and save their face data.
2. **Live Scanner**: The real-time verification page. It checks if the person is real using head movement challenges and pulse analysis before matching their face.
3. **Analytics**: A dashboard that shows recent activity and logs any blocked spoof attempts.

## Getting Started

You'll need Python 3.12 or newer. I highly recommend using a virtual environment to keep things clean.

First, create the environment and activate it:
```bash
python3 -m venv venv
source venv/bin/activate
```

Then install the dependencies:
```bash
pip install -r requirements.txt
```
(Note: The first time you run this, it might verify some large downloads for the face models, so give it a minute.)

## Running the App

Once everything is installed, just run:

```bash
streamlit run app.py
```

It should open up in your browser automatically. If not, check the terminal for the localhost URL.

## Troubleshooting

If you have issues with the camera not showing up, make sure your browser has permission to access the webcam. Also, if you want to use a GPU, you'll need to install the specific GPU version of onnxruntime, but it works fine on CPU too.
