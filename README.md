# youtube-video-summarizer
Developed a FastAPI web app that automates video content analysis. It uses yt-dlp to download YouTube audio, transcribes it locally using OpenAI Whisper, and passes the text to LLaMA 3.1 via the Groq API to instantly generate structured JSON summaries, key takeaways, and sentiment data.

An automated, full-stack backend application that downloads audio from a YouTube video link, converts the speech into clean text using OpenAI's localized Whisper model, and analyzes the transcript via the Groq cloud API using LLaMA to provide structured summaries, key takeaways, and sentiment evaluation.

The application is built on top of high-performance frameworks like **FastAPI** to enable rapid asynchronous requests alongside machine learning pipelines.

---

## 🚀 Key Features

* **Automated Audio Ingestion:** Leverages `yt-dlp` to fetch media links asynchronously and extracts high-quality audio streams using optimized FFmpeg post-processing options.
* **Localized Speech-to-Text Pipeline:** Integrated **OpenAI Whisper** natively using PyTorch to execute heavy transcription workloads entirely locally without depending on external web translation costs.
* **Configurable Summarization Architectures:** Allows custom user parameters to tailor generation styles (Concise Multi-Sentence, Detailed, or Bullet-Points) and localized languages.
* **Strict JSON Schemas:** Forces downstream LLaMA models (`llama-3.1-8b-instant`) to return clean, predictable JSON schemas encapsulating textual summaries, key arrays, and mood analyses.
* **Parallel Client Launch Automation:** Combines localized daemon threading libraries with browser utilities to auto-load the workspace address at root initialization blocks.

---

## 🛠️ Tech Stack & Dependencies

* **Core Backend Framework:** FastAPI, Uvicorn
* **Media Processing Pipelines:** yt-dlp, FFmpeg
* **Localized Speech Recognition AI:** OpenAI Whisper (Base / Small / Medium / Large models running on PyTorch)
* **Cloud AI API Acceleration:** Groq Python Client (LLaMA 3.1 Inference Engine)
* **Validation Layer:** Pydantic

---

## 📂 Project Architecture

```text
├── app.py                # Core FastAPI routing, audio handling, and inference pipeline
├── requirements.txt      # Python dependencies tracking versions
├── templates/
│   └── index.html        # Front-end dashboard view for input submission
└── static/               # Client-side static resource files (CSS, layout scripts)
⚙️ Installation & Setup
1. External System Requirements
Before running the application, make sure your operating system contains FFmpeg. It is mandatory for yt-dlp to extract sound data matrices into the final audio format.

2. Environment Setup
Clone this repository to your localized workspace and install the required Python packages:

Bash
# Clone repository
git clone [https://github.com/yourusername/youtube-video-summarizer.git](https://github.com/yourusername/youtube-video-summarizer.git)
cd youtube-video-summarizer

# Install package matrices
pip install -r requirements.txt
3. Configure API Key
Export your authorized cloud API key as an environment variable to allow your microservice to communicate with inference backends:

Bash
# On Linux/macOS
export GROQ_API_KEY="your_api_key_here"

# On Windows (Command Prompt)
set GROQ_API_KEY="your_api_key_here"
4. Run the Tool
Fire up the local server pipeline:

Bash
python app.py
Note: A background thread will automatically detect runtime stability and open your browser window directly.

🧠 Core Processing Workflow
Link Ingestion & Temporary Buffering: The endpoint isolates target video links and requests a temporary storage directory block to buffer and stream extracted file data.

Local Machine Transcribing: Local neural networks parse target files into strings using selected multi-lingual training weight parameters.

Structured Content Extraction: Transcripts are injected into localized engineering prompts specifying structural output formats, before hitting the cloud pipeline to extract takeaways and sentiment targets.
