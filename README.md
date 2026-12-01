# Emotion-Based-Song-Recommender
A smart song recommendation system that analyzes multiple physiological signals (e.g., facial expressions) to detect user emotions. Based on the detected emotional state, it suggests music tracks that align with or elevate the user’s mood.
# Overview
Music plays a significant role in influencing human emotions. This project aims to enhance the music listening experience by automatically detecting the user's emotional state through a webcam and recommending suitable songs based on the detected emotion, selected language, and preferred singer.

The application is built using Streamlit for rapid web deployment and integrates MediaPipe and TensorFlow for real-time emotion recognition.

### Key Features

-Real-time emotion detection using webcam input
-Facial and hand landmark detection using MediaPipe
-Deep learning–based emotion classification
-Emotion-aware music recommendation
-Automatic redirection to relevant YouTube playlists
-Clean, interactive web interface using Streamlit

## 🛠️ Technology Stack
- **Language:** Python  
- **Web Framework:** Streamlit  
- **Real-Time Video:** Streamlit-WebRTC  
- **Computer Vision:** OpenCV, MediaPipe  
- **Deep Learning:** TensorFlow, Keras  
- **Numerical Computing:** NumPy  
---
## 📂 Project Structure

emotion-based-music-main/
├── music.py # Main application file
├── model.h5 # Trained emotion detection model
├── labels.npy # Emotion labels
├── emotion.npy # Temporary emotion storage
├── README.md # Project documentation
> It is recommended to use a virtual environment.

### 1️⃣ Clone the Repository
cd emotion-based-music-recommender

### 2️⃣ Create and Activate Virtual Environment

-python -m venv venv
-venv\Scripts\activate

### 3️⃣ Install Compatible Dependencies

-pip install tensorflow==2.16.1
-pip install mediapipe==0.10.14
-pip install numpy==1.26.4
-pip install opencv-python==4.8.1.78 opencv-contrib-python==4.8.1.78
-pip install streamlit streamlit-webrtc ml-dtypes==0.3.2

### ▶️ Running the Application
-streamlit run music.py

## How It Works

1. The user enters the **Language** and **Singer**.  
2. The **webcam starts automatically**.  
3. **MediaPipe** extracts facial and hand landmarks.  
4. A trained **deep Learning model** predicts the user’s emotion.  
5. On clicking **“Recommend Me Songs”**, the user is redirected to a YouTube playlist based on:
   - Detected emotion  
   - Selected language  
   - Preferred singer  

### Emotions Detected

- Happy 😊  
- Sad 😢  
- Angry 😠  
- Neutral 😐  
- Surprised 😲  
- RocRock 😁🤘  


### The Emotions Detected-
### -rocrock
<img width="833" height="814" alt="Screenshot 2026-01-10 031040" src="https://github.com/user-attachments/assets/efd09dde-9af8-4de7-8916-c91949e7f0f0" />

### -happy
<img width="758" height="851" alt="Screenshot 2026-01-10 031059" src="https://github.com/user-attachments/assets/6aef8646-3d68-4a6e-933e-8cb3626ed90e" />

### Future Improvements
-Spotify integration
-Mobile-friendly UI
-Multi-face emotion detection
-Emotion history & analytics
-More accurate deep learning model

### Focus Areas: 
Artificial Intelligence, Machine Learning, Computer Vision

### Song Recommendations-

### For Happy -

<img width="1919" height="1019" alt="Screenshot 2026-01-10 041529" src="https://github.com/user-attachments/assets/eb0ced6c-4710-4a3a-bc5b-ec9dac980356" />

### For rocrock-

<img width="1919" height="1017" alt="Screenshot 2026-01-10 041726" src="https://github.com/user-attachments/assets/5a974d83-a0f0-4674-9e9d-a3b1a541473e" />

### Author
# Subham Bisht
Computer Science Engineer
