# Currency Converter

A simple, modern, real-time currency conversion web application. It features a clean, responsive user interface built using vanilla web technologies and fetches live conversion rates from the ExchangeRate-API.

## ✨ Features
- **Real-Time Data**: Dynamic currency rates pulled live on demand.
- **Wide Coverage**: Supports over 150 global currencies listed in [currency-codes.js](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/currency-codes.js).
- **Responsive Design**: Adapts beautifully to mobile, tablet, and desktop viewports.
- **Easy Customization**: Minimal structure and separated configuration files.

## 🛠️ Tech Stack
- **HTML5**: Structured semantic interface.
- **CSS3**: Premium custom typography (Poppins) and styling.
- **JavaScript (ES6+)**: Fetch API integration, DOM manipulation, and dynamic client-side conversion logic.
- **API Support**: Powered by [ExchangeRate-API](https://www.exchangerate-api.com/).

## 📂 Project Structure
- [index.html](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/index.html) — Application structure.
- [style.css](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/style.css) — Custom stylesheets.
- [script.js](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/script.js) — Core calculation logic and external API fetch calls.
- [currency-codes.js](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/currency-codes.js) — List of supported country currency codes.
- [apikey.js](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/apikey.js) — API credential configuration.
- [app-icon.svg](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/app-icon.svg) — Application brand asset.

## 🚀 Getting Started

### 1. Prerequisites
You need an API key from [ExchangeRate-API](https://www.exchangerate-api.com/) to fetch live rates.

### 2. Configure the API Key
Open [apikey.js](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/apikey.js) and insert your API key:
```javascript
let apiKey = "YOUR_API_KEY_HERE";
```

### 3. Run Locally
Simply open [index.html](file:///d:/projects/Currency-Converter/Currency-Converter/Currency%20Converter/index.html) in any modern web browser.
