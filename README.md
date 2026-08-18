# 🔗 URL Shortener

A full-stack URL shortening application that converts long URLs into short, shareable links — similar to bit.ly. Built to demonstrate backend API design, database schema modeling, and deployment.

## 🚀 Live Demo
[https://url-shortener-byri.onrender.com](https://url-shortener-byri.onrender.com)

## 🛠️ Tech Stack
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas (via Mongoose)
- **Frontend:** HTML, CSS, JavaScript (vanilla)
- **Deployment:** Render (backend), MongoDB Atlas (database)

## ✨ Features
- Shorten any long URL into a compact, random short code
- Redirect from short URL to the original long URL
- Track click count for each shortened URL
- Simple, responsive frontend interface

## 📐 How It Works
1. User submits a long URL via the frontend form
2. Backend generates a unique short code using `shortid`
3. The mapping (long URL ↔ short code) is stored in MongoDB
4. When someone visits the short URL, the server looks up the original URL and redirects the user, incrementing the click counter

## 🗂️ Database Schema
```javascript
{
  longUrl: String,      // original URL
  shortCode: String,    // unique generated code
  clicks: Number,       // number of times visited
  createdAt: Date        // timestamp
}
```

## 📡 API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/shorten` | Accepts a long URL, returns a shortened URL |
| GET | `/:shortCode` | Redirects to the original long URL |

## 🖥️ Run Locally

```bash
# Clone the repo
git clone https://github.com/Misspri16/url-shortener.git
cd url-shortener

# Install dependencies
npm install

# Create a .env file with:
MONGO_URI=your_mongodb_connection_string
PORT=5000

# Start the server
node server.js
```
Visit `http://localhost:5000` in your browser.

## 🔮 Future Improvements
- Custom short code aliases
- User authentication to manage personal links
- Analytics dashboard (clicks over time, location, device)
- Rate limiting to prevent abuse