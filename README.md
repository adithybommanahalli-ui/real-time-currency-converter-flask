# 💱 Real-Time Currency Converter

A multilingual web application built with **Flask** that converts currencies in real time using the [ExchangeRate-API](https://www.exchangerate-api.com/), supporting 30+ currencies and 11 languages.

## Illustrated walkthrough

[![Convert a sample amount and export its history](docs/walkthrough.gif)](https://raw.githubusercontent.com/adithybommanahalli-ui/real-time-currency-converter-flask/master/docs/walkthrough.mp4)

[Download the 12-second video with sound (MP4)](https://raw.githubusercontent.com/adithybommanahalli-ui/real-time-currency-converter-flask/master/docs/walkthrough.mp4)

## ✨ Features

- 🌐 **Multilingual UI** — English, Hindi, Kannada, Spanish, French, German, Chinese, Arabic, Japanese, Russian, and Portuguese
- 💱 **Real-time conversion** for 30+ currencies using live exchange rates
- 📜 **Conversion history** tracked per session
- 📥 **CSV export** of conversion history
- 🎨 Clean, responsive UI with GMU-branded styling

## 🛠️ Tech Stack

- **Backend:** Flask (Python)
- **Frontend:** HTML, Jinja2 templates, CSS
- **API:** [ExchangeRate-API v6](https://www.exchangerate-api.com/)
- **Deployment:** Gunicorn (Procfile included for platforms like Heroku/Render)

## 📂 Project Structure

```
.
├── Real_Time_Currency_Converter.py   # Main Flask application
├── requirements.txt                  # Python dependencies
├── Procfile                          # Deployment entry point
├── static/
│   └── style.css                     # App styling
└── templates/
    ├── language.html                 # Language selection page
    ├── index.html                    # Currency converter form
    ├── result.html                   # Conversion result + history
    └── error.html                    # Error page
```

## ⚙️ Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/adithybommanahalli-ui/real-time-currency-converter-flask.git
   cd real-time-currency-converter-flask
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Add your API key**

   The [Flask application](Real_Time_Currency_Converter.py) reads the `API_KEY` constant for ExchangeRate-API requests. Use your own key in a local copy and keep it out of commits. For a deployment, change the application to read the key from the environment before publishing the build.

5. **Run the app**
   ```bash
   python Real_Time_Currency_Converter.py
   ```

   The app will be available at `http://127.0.0.1:5000/`

### Check the converter

Choose a language, convert an amount and download the history. The `/download` route returns `history.csv` for the current session. If the session has no conversions, it redirects to the converter.

## 🚀 Deployment

This project includes a `Procfile` for deployment with Gunicorn:
```
web: gunicorn Real_Time_Currency_Converter:app
```

It can be deployed directly to platforms like **Render**, **Heroku**, or **Railway**.

## 🔄 How It Works

1. User selects a preferred language on the home page.
2. User selects "From" and "To" currencies along with an amount.
3. The app fetches live exchange rates from ExchangeRate-API.
4. The converted value is displayed, and the conversion is added to the session history.
5. Users can download their conversion history as a CSV file.

## 📚 Project Information

This project is part of a **Project-Based Learning (PBL)** initiative by a student of [GM University, Davangere](https://gmu.ac.in).

- 📽️ **Demo Video:** [Watch on YouTube](https://youtu.be/dujdUix0awc?si=M9-dPmXrLbyQuzER)
- 📁 **Project Files:** [Google Drive](https://drive.google.com/drive/folders/1okWNH4Lq5AuxkBoUjLjdnAESTdRSKkp6)

## 📄 License

This project is for educational purposes as part of academic coursework.

CSE Department, GM University, Davangere

## Author

Aditya Basavaraj
