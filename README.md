# 🌎 Ecosphere: Conscious Shopping Intelligence Layer

Ecosphere is a hybrid sustainability intelligence layer that enhances e-commerce platforms (Amazon & Flipkart) with real-time carbon insights, material inference, and smart sustainable alternatives.

---

## 🧩 Project Structure

- **`sustainability-layer/`**: The browser extension (Chrome/Edge).
- **`sustainability-backend/`**: Python FastAPI backend with Groq Llama-3 integration.

---

## ⚡ Quick Start for your Hackathon

### 1. The Backend (Python AI Engine)
The backend uses **Groq (Llama-3.3-70B)** for real-time sustainability reasoning.

1.  **Navigate** to `sustainability-backend/`.
2.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Configure API Key**:
    Copy `.env.example` to `.env` and add your Groq API Key:
    ```bash
    GROQ_API_KEY=your_gsk_key_here
    ```
4.  **Start the server**:
    ```bash
    python -m uvicorn main:app --reload
    ```
    *Server runs on: http://localhost:8000*

### 2. The Browser Extension
The extension injects the Ecosphere layer into Amazon and Flipkart.

1.  Open Chrome and navigate to `chrome://extensions/`.
2.  Enable **Developer Mode** (top-right).
3.  Click **Load unpacked**.
4.  Select the `sustainability-layer/` folder.
5.  Start shopping! The Ecosphere engine will slide in automatically.

---

## 📱 Mobile Native Integration Strategy
To integrate this into a mobile app (React Native/Flutter):
1.  Use a **WebView** to load Amazon/Flipkart.
2.  **Inject** `content.js` into the WebView on page load.
3.  Replace `addPoints()` in `content.js` with `window.postMessage()` to sync points natively.
4.  Dock the floating UI to the bottom for a native mobile feel.

🚀 **Go win that hackathon!**
