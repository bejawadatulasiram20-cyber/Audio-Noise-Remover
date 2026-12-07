# 🎧 Audio Noise Remover

A web application that helps reduce unwanted background noise in audio recordings. Upload an audio file through the browser, process it with a Python Flask backend, and download the cleaned result as a WAV file.
## 🌐 Live Demo

Try the application here: [Audio Noise Remover – Live App](https://audio-noise-remover-tsqx.onrender.com)

Upload an audio file, click **Upload & Process**, and download the cleaned WAV file.

## ✨ Features

- Upload audio by browsing or dragging and dropping a file.
- Preview selected audio before processing.
- Supports MP3, WAV, M4A and OGG file extensions.
- Uses Librosa to load audio and Noisereduce to perform noise reduction.
- Uses SoundFile to save the processed audio as WAV.
- Downloads the result as `cleaned_audio.wav`.
- Includes a server health-check endpoint.

## ⚙️ How It Works

1. Select or drag an audio file into the upload area.
2. Preview the selected audio.
3. Click **Upload & Process**.
4. Flask receives and validates the uploaded file.
5. Librosa loads the audio as mono.
6. The first 0.5 seconds are used as the noise sample.
7. Noisereduce processes the audio.
8. The cleaned audio is returned as a WAV download.

**Tip:** For better results, the first 0.5 seconds should contain representative background noise without the main speech or sound you want to preserve.

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Backend | Python, Flask |
| Audio processing | Librosa, Noisereduce |
| Audio handling | SoundFile |
| Frontend | HTML, CSS, JavaScript |
| Cross-origin support | Flask-CORS |

## 📁 Project Structure

```text
Audio-Noise-Remover/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    ├── script.js
    └── style.css
```

The `uploads/` and `outputs/` directories are created automatically.

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/bejawadatulasiram20-cyber/Audio-Noise-Remover.git
cd Audio-Noise-Remover
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Displays the upload page |
| GET | `/health` | Checks server status |
| POST | `/process` | Processes uploaded audio |

### Health Check Response

```json
{
  "status": "Server is running"
}
```

The `/process` endpoint accepts a multipart form-data file using the field name `audio`.

## 💡 Current Implementation Notes

- Audio is processed in mono.
- The original sample rate is retained.
- The first 0.5 seconds are used as the noise reference.
- Uploaded input files are removed after processing.
- Processed files are stored in the `outputs/` directory.
- Noise reduction quality depends on the input recording.

## 🔮 Future Improvements

- Allow users to select their own noise sample.
- Add adjustable noise-reduction strength.
- Display processing progress.
- Improve error handling.
- Add automatic cleanup of generated files.
- Add automated tests.

## 👨‍💻 Author

**Bejawada Tulasi Ram**

B.Tech – Electronics and Communication Engineering

GitHub: [@bejawadatulasiram20-cyber](https://github.com/bejawadatulasiram20-cyber)

---

*Developed as a Python and audio signal-processing project.*
