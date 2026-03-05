# 📰 NewsMag - React + Vite

**NewsMag** is a simple React news web application built with **Vite** and **Bootstrap 5**.  
It fetches the latest news from different categories using the [News API](https://newsapi.org/) and displays them in a card layout.

---

## 🚀 Features

- Browse news by categories: **General, Technology, Business, Health, Sports, Entertainment**
- Responsive design using **Bootstrap 5**
- Display news title, description, image, and "Read More" link
- Easily extendable for more features

---

## 📦 Getting Started

Follow these steps to run the project locally:

### 1. Clone the repository

```bash
git clone https://github.com/ishani-06/NewsMag.git
cd NewsMag
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure API key

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Open `.env` and replace the placeholder with your News API key:

```env
VITE_API_KEY=your_real_news_api_key_here
```

You can get your free API key from:  
https://newsapi.org/

### 4. Run the project

```bash
npm run dev
```

Open the link provided by Vite (usually http://localhost:5173) in your browser.

Click on categories in the navbar to see the latest news.

---

## 🛠️ Tech Stack

- React
- Vite
- Bootstrap 5
- News API

---

## 📄 License

This project is created for learning purposes.