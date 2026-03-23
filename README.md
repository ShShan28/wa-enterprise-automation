# WhatsApp Sender Pro - Enterprise Edition v4.0

An enterprise-grade, browser-based WhatsApp bulk sending and automation tool. Designed for large-scale campaigns, it features an intelligent progressive delay system, IndexedDB for handling heavy file attachments without crashing, and automated plan renewal notifications.

## 🚀 Key Features

* **Smart Bulk Sending:** Send to 5000+ contacts with advanced anti-ban controls, including progressive delays and random jitter.
* **Heavy-Duty Scheduler:** Uses an IndexedDB split-storage architecture to queue large (up to 30MB) file attachments without consuming frontend memory.
* **Dynamic Auto-Responder:** Automatically checks and sends Welcome, Renewal, and Expiry messages to clients based on customizable dates.
* **Document Watermarking:** Integrates with a local Python backend to apply dynamic text watermarks (Name + Phone) to images and PDFs on the fly.
* **Data Safety:** Built-in duplicate prevention, detailed activity logging, and 1-click JSON backup/restore functionality.

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Bootstrap 5, Vanilla JavaScript (ES6+)
* **Storage:** IndexedDB (for heavy background data), LocalStorage (for lightweight UI state)
* **Backend:** Python/Flask (for dynamic file watermarking)

## 🐍 Backend Setup (Watermark Server)

To use the dynamic document and image watermarking feature, you need to run the included Python server (`server.py`).

1. Ensure you have Python installed on your machine.
2. Install the required dependencies using pip:
   ```bash
   pip install Flask Flask-Cors Pillow pypdf reportlab
