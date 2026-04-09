# Desktop Visual Question Answering (VQA)

A fully local, desktop-based Visual Question Answering (VQA) application using Python. This application allows you to upload document images (like invoices), extracts the text via OCR, and answers your natural language questions about the document using the local Phi-3 Small Language Model.

The application runs entirely on your machine. **No data is sent to the cloud, and no API keys are required.**

---

## Prerequisites & System Installation

Before running the Python application, you must install two critical system dependencies: **Tesseract OCR** and **Ollama**. Below are the setup instructions specifically tailored for macOS.

### 1. Install Tesseract OCR

Tesseract is the underlying engine responsible for extracting text from your uploaded images.

1. Open your terminal.
2. Install Tesseract using Homebrew:
   ```bash
   brew install tesseract
   ```
3. To verify the installation, run:
   ```bash
   tesseract --version
   ```

   *You should see version details printed in the terminal.*

### 2. Install Ollama

Ollama is a tool that allows you to run open-source large language models locally.

1. Download Ollama for macOS from their official website: [https://ollama.com/download/mac](https://ollama.com/download/mac)
2. Unzip the downloaded file and move the **Ollama** app to your `Applications` folder.
3. Open the Ollama app. It will guide you through a brief setup to install its command-line tool.

### 3. Download the Phi-3 Model

Once Ollama is installed and running (you should see its icon in your menu bar), you need to pull the `phi3` model so the application can use it.

1. Open your terminal and run the following command:
   ```bash
   ollama pull phi3
   ```
2. Wait for the download to complete. This will fetch the Phi-3 lightweight model to your local machine.

---

## Setting Up the Python Environment

After setting up the system dependencies, prepare the Python environment to run the application.

1. **Navigate to the project folder:**

   ```bash
   cd /Users/chethanpasupulety/Documents/sem10/docvqa
   ```
2. **(Optional but recommended) Create a virtual environment:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
3. **Install the required Python packages:**

   ```bash
   pip install -r requirements.txt
   ```

   *This installs PyQt6 (for the graphical interface), pytesseract (the Python wrapper for Tesseract), Ollama's Python library, and Pillow (for image processing).*

---

## Running the Application

Once everything is installed, you can launch the desktop application:

```bash
python main.py
```

### Usage Instructions:

1. When the app opens, click the **"Upload Document Image"** button.
2. Select an image (e.g., a PNG or JPG invoice). The image will be displayed on the screen.
3. In the text box at the bottom, type your question (e.g., *"What is the total amount due?"* or *"Who is the invoice billed to?"*).
4. Click **"Ask"** or press Enter.
5. The application will show a status of "Extracting text..." and then "Generating answer...". Once the model finishes thinking, the answer will appear in the text area at the very bottom!

---

## Troubleshooting

- **"Tesseract OCR engine is not installed..." popup:** Ensure you ran `brew install tesseract` and that it is available in your system's PATH. Restart your IDE or terminal if you just installed it.
- **"Ollama is running, but the 'phi3' model is not pulled..." popup:** Ensure you ran `ollama pull phi3` in your terminal.
- **"Ollama service does not appear to be running..." popup:** Make sure the Ollama application is actually running on your Mac (look for the llama icon in your top menu bar).
