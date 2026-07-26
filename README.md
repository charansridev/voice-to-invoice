# 🎙️ Voice to Invoice Telegram Bot (n8n Workflow)

An automated, AI-powered invoice generation bot for small shop owners and merchants. By simply sending a voice note on Telegram describing a customer's order, this workflow transcribes the audio, extracts structured billing data using Google Gemini AI, renders a clean HTML invoice, converts it to PDF, and sends the completed invoice back to Telegram in seconds.

---

## 🌟 Key Features

- **Voice Note Input**: Speak naturally in your native language or accent on Telegram detailing the customer name, items, quantities, and prices.
- **AI-Powered Data Extraction**: Powered by Google Gemini (`gemini-2.5-flash`) to accurately parse billing details into structured JSON.
- **Automated HTML & PDF Rendering**: Formats structured data into a professional invoice document.
- **Instant Telegram Delivery**: Automatically uploads and returns the generated PDF directly inside the chat.
- **Time Saver for Merchants**: Eliminates manual POS or paper billing clutter during busy store hours.

---

## 🏗️ Architecture & Workflow Pipeline

```mermaid
flowchart LR
    A[Telegram Voice Note] --> B[Get Audio File]
    B --> C[Transcribe via Gemini AI]
    C --> D[Extract Billing JSON]
    D --> E[Generate Invoice HTML]
    E --> F[Convert HTML to PDF via PDFShift]
    F --> G[Send PDF Document on Telegram]
```

1. **Telegram Trigger**: Triggers when a user sends a voice note to the Telegram Bot.
2. **Get Audio File**: Fetches the binary voice recording file from Telegram servers.
3. **Transcribe & Extract**: Transcribes the recording and extracts customer name, line items (name, quantity, unit price), and total amount using Gemini.
4. **Generate HTML**: Formats the extracted JSON data into an HTML invoice template.
5. **Convert to PDF**: Calls the PDFShift API to render the HTML string into a downloadable PDF document.
6. **Send Document**: Sends the generated PDF back to the Telegram chat.

---

## 📋 Prerequisites

Before setting up the workflow, make sure you have:

1. **n8n Instance**:
   - Cloud account at [n8n.cloud](https://n8n.cloud) OR a self-hosted n8n server (v1.x+).
2. **Telegram Bot Token**:
   - Created via [@BotFather](https://t.me/BotFather) on Telegram.
3. **Google Gemini API Key**:
   - Obtained from [Google AI Studio](https://aistudio.google.com/).
4. **PDFShift API Key**:
   - Free/Paid API key from [PDFShift.io](https://pdfshift.io/).

---

## 🚀 Setup & Installation Guide

### Step 1: Create a Telegram Bot
1. Open Telegram and search for `@BotFather`.
2. Send `/newbot` and follow the prompts to name your bot and choose a username.
3. Copy the **HTTP API Token** provided by BotFather (e.g., `123456789:ABCdefGhIJKlmNoPQRsTUVwxyZ`).

### Step 2: Get Google Gemini API Key
1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Click **Get API key** and generate a new key for Gemini models (`gemini-2.5-flash`).

### Step 3: Get PDFShift API Key
1. Sign up at [PDFShift.io](https://pdfshift.io/).
2. Copy your API Key from the dashboard.

### Step 4: Import Workflow into n8n
1. Open your n8n Dashboard.
2. Click **Workflows** > **Add Workflow**.
3. In the top-right menu (`...`), select **Import from File**.
4. Choose the [`My workflow 18190 (1).json`](My%20workflow%2018190%20%281%29.json) file from this repository.

### Step 5: Configure Credentials in n8n

#### A. Telegram Credentials
1. Click on the **Telegram Trigger** or **Get a file** node.
2. Under **Credential for Telegram API**, select **Create New Credential**.
3. Paste your **Telegram Bot Token** from Step 1 and save.

#### B. Google Gemini Credentials
1. Click on the **Google Gemini Chat Model** / **Transcribe a recording** node.
2. Under **Credential for Google Gemini**, select **Create New Credential**.
3. Paste your **Google Gemini API Key** from Step 2 and save.

#### C. PDFShift HTTP Request Credentials
1. Double-click the **HTTP Request** node.
2. In **Headers** > `authorization`, update `Basic YOUR_PDFSHIFT_API_KEY_HERE` with your actual PDFShift key:
   - Example: `Basic sk_abc123456789...`

---

## 🧪 Testing & Usage

1. Open your n8n workflow and click **Test workflow** (or toggle **Active** to `ON`).
2. Open Telegram and search for your bot.
3. Send a voice message describing an order.
   > **Example Voice Prompt:**
   > *"Bill to Rahul Sharma. 5 Executive Office Chairs at 1200 rupees each. Total is 6000."*
4. Within a few seconds, the bot will respond with a generated **Invoice PDF**!

---

## 🛠️ Customization

- **Invoice Design**: Edit the HTML & CSS template inside the **Code in JavaScript** node to customize store logos, colors, business address, and tax calculations.
- **LLM Schema**: Adjust the prompt inside the **Basic LLM Chain** node to extract additional fields like Tax ID, Discount, Payment Mode, or Shipping Address.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
