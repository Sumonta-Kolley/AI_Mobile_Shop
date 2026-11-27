<div align="center">

# 📱 AI Mobile Shop Management System

### Manage a mobile phone store's inventory and get smart recommendations from Google Gemini, all in a clean Gradio dashboard.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-Web%20UI-F97316?logo=gradio&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini%20AI-4285F4?logo=googlegemini&logoColor=white)
![Data](https://img.shields.io/badge/Storage-In--memory-lightgrey)

</div>

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🗂️ The Ten Tabs](#️-the-ten-tabs)
- [🧭 How It Works](#-how-it-works)
- [🧰 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [📚 Sample Inventory](#-sample-inventory)
- [🚀 Getting Started (Step by Step)](#-getting-started-step-by-step)
- [💬 Example Questions for the AI](#-example-questions-for-the-ai)
- [⚙️ Customising the Project](#️-customising-the-project)
- [🧯 Troubleshooting](#-troubleshooting)
- [⚠️ Limitations](#️-limitations)
- [🗺️ Ideas for Improvement](#️-ideas-for-improvement)
- [📄 License](#-license)

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 📋 | **Inventory browser** | View every phone with price, RAM, storage, rating and stock. |
| 🔍 | **Search** | Find phones by brand or model name. |
| 💰 | **Budget filter** | Show phones within a price limit, best rated first. |
| ➕ | **Add / 🗑️ Delete** | Add new phones and remove old ones. IDs are assigned automatically. |
| 🛒 | **Purchase** | Process a sale that lowers stock by one, with out-of-stock protection. |
| 📈 | **Statistics** | Total models, total stock, average price and the top-rated phone. |
| ✨ | **Gemini assistant** | Ask free-form questions about the current inventory. |
| 🎯 | **AI recommendation** | Enter a budget and a usage type to get a suggested phone and an alternative. |
| ⚖️ | **AI comparison** | Compare two phones head-to-head on price, specs, value and stock. |
| 🛡️ | **Grounded answers** | The AI is told to use only the real inventory and not to invent specifications. |

---

## 🗂️ The Ten Tabs

| Tab | What you do there |
|---|---|
| 📋 **Inventory** | Click **Show All Mobiles** to list the stock. |
| 🔍 **Search** | Type a brand or model (for example `Samsung`, `Pixel`) and search. |
| 💰 **Budget** | Enter a maximum price in ₹ and see matching phones. |
| ➕ **Add Mobile** | Fill in brand, model, price, RAM, storage, rating and stock. |
| 🗑️ **Delete** | Enter a phone's ID to remove it. |
| 🛒 **Purchase** | Enter a phone's ID to sell one unit. |
| 📈 **Statistics** | Generate a summary of the shop. |
| ✨ **Gemini AI Assistant** | Ask any question about the inventory. |
| 🎯 **AI Recommendation** | Give a budget and usage (gaming, photography, office, general). |
| ⚖️ **AI Comparison** | Type two phone names to compare. |

---

## 🧭 How It Works

```mermaid
flowchart LR
    U["👤 Shop user"] --> A["app.py<br/>Gradio interface"]
    A --> B["mobile_shop.py<br/>business logic"]
    B --> C[("mobiles list<br/>(in memory)")]
    B -- "AI tabs only" --> D["☁️ Google Gemini API"]
    D --> B
    B --> A
    A --> U
```

1. `mobile_shop.py` holds the phone data (a Python list of dictionaries) and all the logic: search, add, delete, purchase, statistics and the three Gemini functions.
2. `app.py` builds the Gradio interface and connects every button to a function.
3. The regular tabs work **without** any API key. Only the three AI tabs call Gemini.
4. For AI tabs, the relevant inventory is placed in the prompt, so Gemini answers from your real stock.

---

## 🧰 Tech Stack

| Tool | Used for |
|---|---|
| **Python** | Application logic using lists, dictionaries, `filter`, `sorted` and `max` |
| **Gradio** | Web interface with tabs, buttons and Markdown output |
| **google-genai** | Official Google Gen AI SDK for calling Gemini |

---

## 📂 Project Structure

```text
ai-mobile-shop/
├── app.py               # 🖥️ Gradio interface (10 tabs)
├── mobile_shop.py       # 🧠 Inventory data, shop logic and Gemini functions
├── requirements.txt     # 📋 Dependencies
├── .gitignore           # 🚫 Keeps private files out of GitHub
└── README.md
```

> 💡 The Gradio file must be named `app.py` to match the run command below. `mobile_shop.py` must keep its name because `app.py` imports it.

---

## 📚 Sample Inventory

The app starts with six phones:

| ID | Phone | Price | RAM | Storage | Rating | Stock |
|---|---|---|---|---|---|---|
| 1 | Samsung Galaxy S25 | ₹79,999 | 12GB | 256GB | 4.7 | 10 |
| 2 | Apple iPhone 16 | ₹79,900 | 8GB | 128GB | 4.8 | 8 |
| 3 | OnePlus OnePlus 13 | ₹69,999 | 12GB | 256GB | 4.6 | 12 |
| 4 | Google Pixel 9 | ₹74,999 | 12GB | 256GB | 4.5 | 7 |
| 5 | Xiaomi Xiaomi 15 | ₹59,999 | 12GB | 256GB | 4.4 | 15 |
| 6 | Realme GT 7 | ₹42,999 | 12GB | 256GB | 4.3 | 20 |

---

## 🚀 Getting Started (Step by Step)

### ✅ Prerequisites

- **Python 3.10 or newer**
- **pip**
- *(Only for the AI tabs)* a free **Gemini API key** from [Google AI Studio](https://aistudio.google.com/app/apikey)

---

### Step 1 · Get the project

```bash
git clone <your-repository-url>
cd ai-mobile-shop
```

Or download the ZIP and extract it.

---

### Step 2 · Create a virtual environment

**Windows (PowerShell)**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

✅ You should see `(.venv)` at the start of your prompt.

---

### Step 3 · Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

### Step 4 · Set your Gemini API key 🔑

This project reads the key from the **`GEMINI_API_KEY` environment variable**. It does **not** read a `.env` file, so set it in your terminal before launching.

**Windows (PowerShell), current terminal only**

```powershell
$env:GEMINI_API_KEY = "your_api_key_here"
```

**Windows, permanent** (then **restart your terminal**)

```powershell
setx GEMINI_API_KEY "your_api_key_here"
```

**macOS / Linux**

```bash
export GEMINI_API_KEY="your_api_key_here"
```

> 🔒 Never put your key in the code or upload it to GitHub.
> 💡 Skip this step if you only want the inventory features. The three AI tabs will simply say "Gemini API key is not configured."

---

### Step 5 · Launch the app 🚀

```bash
python app.py
```

Open the URL printed in the terminal (usually **http://localhost:7860**).

---

### Step 6 · Take a tour 🧭

1. **Inventory:** click *Show All Mobiles*.
2. **Budget:** set `60000` and find phones.
3. **Purchase:** buy phone ID `6`, then check the inventory again to see stock drop from 20 to 19.
4. **Add Mobile:** register a new phone and find it in the inventory.
5. **Statistics:** generate the shop summary.
6. **Gemini AI Assistant:** ask a question (needs the API key).
7. **AI Comparison:** compare `Samsung Galaxy S25` with `Apple iPhone 16`.

---

## 💬 Example Questions for the AI

| Tab | Try this |
|---|---|
| ✨ Assistant | *"Which phone has the best rating and costs under ₹75,000?"* |
| ✨ Assistant | *"I want the cheapest phone with 12GB RAM."* |
| ✨ Assistant | *"Which phones are low in stock?"* |
| 🎯 Recommendation | Budget `70000`, usage `Gaming` |
| 🎯 Recommendation | Budget `50000`, usage `Photography` |
| ⚖️ Comparison | `Samsung Galaxy S25` vs `Google Pixel 9` |

> ⚠️ **Comparison tab names:** type the **brand followed by the model**, exactly as in the table above. For example, `OnePlus OnePlus 13` and `Xiaomi Xiaomi 15`. Typing just `OnePlus 13` returns "First mobile not found."

---

## ⚙️ Customising the Project

| What to change | Where |
|---|---|
| **Starting phones** | The `mobiles` list at the top of `mobile_shop.py` |
| **AI model** | The `model="..."` value in `mobile_shop.py`. It appears in **three** places (`ask_gemini`, `ai_recommendation`, `compare_mobiles`). |
| **AI instructions** | The prompt text inside each of those three functions |
| **Look and colours** | `gr.themes.Soft(...)` in `app.py` |
| **Port and network access** | `app.launch(...)` at the bottom of `app.py` |

---

## 🧯 Troubleshooting

| Problem | Fix |
|---|---|
| "Gemini API key is not configured." | Set `GEMINI_API_KEY` (Step 4) in the **same terminal** you launch from, or restart the terminal after `setx`. |
| `ModuleNotFoundError` | Activate your virtual environment and run `pip install -r requirements.txt`. |
| Model not found or API error on AI tabs | Check that the `model=` name in `mobile_shop.py` is a currently available Gemini model, and update all three places if you change it. |
| `API key not valid` | Copy a fresh key from Google AI Studio. |
| Quota or rate-limit error | Wait a minute, or check your usage limits in Google AI Studio. |
| "First mobile not found." in comparison | Type brand + model exactly, such as `Samsung Galaxy S25`. |
| Error when deleting or buying with an empty ID box | Enter a numeric ID first. |
| Added or deleted phones vanished | Data is stored in memory only and resets when the app restarts. |
| Port 7860 already in use | Close the other app, or set `server_port=7861` inside `app.launch(...)`. |

---

## ⚠️ Limitations

- 💾 **No saved data.** All changes (added, deleted, sold phones) are lost when you stop the app.
- 🌐 `app.launch(server_name="0.0.0.0")` makes the app reachable by **other devices on your network**, and there is no login. Anyone who can open the page can delete stock. For personal use, change it to `app.launch()` so it is only available on your own computer.
- 🔤 The comparison tab needs the exact **brand + model** text.
- 🧮 Add Mobile has little validation: empty fields or negative prices are accepted.
- 🧠 The AI sees the inventory only at the moment you ask, and can still make mistakes. Check important details in the Inventory tab.
- 🎓 This is a learning project, not a point-of-sale system.

---

## 🗺️ Ideas for Improvement

- [ ] Save inventory to SQLite or a JSON file so it survives restarts
- [ ] Validate inputs (required fields, positive prices, rating 0 to 5)
- [ ] Let the comparison tab use dropdowns instead of typed names
- [ ] Support buying several units at once and keep a sales history
- [ ] Add edit/update for existing phones
- [ ] Add charts for stock and price
- [ ] Add a login for the admin tabs (Add, Delete)
- [ ] Deploy on Hugging Face Spaces (store the API key as a secret)

---

## 📄 License

No license is currently specified. Add a `LICENSE` file (for example MIT) before sharing or redistributing the project.

---

<div align="center">

**Built with Gradio 🎛️ · Powered by Google Gemini ✨ · Smart shopping, simply 📱**

⭐ If this project helped you, consider giving it a star!

</div>
