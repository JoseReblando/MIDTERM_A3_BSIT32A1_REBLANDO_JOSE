# Quick Start Guide

## ✅ Project Setup Complete!

Your Random Quote Generator React app is ready to go. Follow these steps to run and deploy it.

## 1. Install Dependencies

```bash
npm install
```

## 2. Run the Application

You need **TWO terminal windows** - one for React, one for JSON Server.

### Terminal 1: Start React Dev Server
```bash
npm run dev
```
- Opens automatically at http://localhost:5173
- Hot reload enabled - changes appear instantly

### Terminal 2: Start JSON Server (Mock Backend)
```bash
npm run server
```
- API runs at http://localhost:3000/quotes
- Serves quotes from `db.json`

## 3. Test the App

1. Home page shows a random quote
2. Use category filters: All, Sweet, Funny, Dark, Sarcastic
3. Click "Get Another Quote" button
4. Go to "Add Quote" tab to add a new quote
5. New quotes are saved in `db.json`

## 4. Create GitHub Repository

### Option A: Using GitHub Web Interface
1. Go to https://github.com/new
2. Repository name: `MIDTERM_A3_32A1_REBLANDO_JJOSE`
3. **Do NOT initialize with README** (we already have one)
4. Click "Create repository"
5. Follow GitHub's instructions:

```bash
git remote add origin https://github.com/YOUR_USERNAME/MIDTERM_A3_32A1_REBLANDO_JJOSE.git
git branch -M main
git push -u origin main
```

### Option B: Using GitHub CLI (if installed)
```bash
gh repo create MIDTERM_A3_32A1_REBLANDO_JJOSE --source=. --remote=origin --push
```

## 5. Record GIF Demo

Use tools like:
- **ScreenToGif** (Windows) - Free, simple, creates .gif directly
- **ShareX** - Free, powerful screen capture
- **Gyroflow Toolbox** - Free GIF creator
- **LICEcap** - Simple and lightweight

### What to Record:
1. App loading with Home page
2. Clicking "Get Another Quote" 2-3 times
3. Filtering by different categories
4. Adding a new quote and seeing it appear
5. **Save as GIF** and commit to GitHub

## 6. Final GitHub Commit

```bash
git add .
git commit -m "Add app demo GIF"
git push
```

## Project Structure

```
MIDTERM_A3_32A1_REBLANDO_JJOSE/
├── src/
│   ├── api/
│   │   └── quoteService.js       # API calls
│   ├── components/
│   │   ├── Navbar.jsx            # Navigation
│   │   ├── QuoteCard.jsx         # Quote display
│   │   ├── FilterBar.jsx         # Category filter
│   │   └── AddQuoteForm.jsx      # Add quote form
│   ├── pages/
│   │   ├── Home.jsx              # Main page
│   │   └── AddQuote.jsx          # Add quote page
│   ├── App.jsx                   # Routing
│   ├── main.jsx                  # Entry point
│   └── index.css                 # Styles
├── db.json                       # Mock database
├── package.json                  # Dependencies
├── vite.config.js                # Vite config
├── index.html                    # HTML entry
├── .env                          # API URL
├── .gitignore                    # Git ignore rules
└── README.md                     # Documentation
```

## Troubleshooting

### Port Already in Use
- React (5173): Change in `vite.config.js`
- JSON Server (3000): Add `--port 3001` to server script

### API Connection Error
- Ensure JSON Server is running
- Check `.env` has correct VITE_API_URL
- Both servers should be active simultaneously

### Can't Install Dependencies
```bash
# Clear npm cache
npm cache clean --force
rm -r node_modules package-lock.json
npm install
```

## Requirements Checklist

- ✅ React app with Vite
- ✅ React Router for navigation
- ✅ API service layer (quoteService.js)
- ✅ JSON Server for mock backend
- ✅ Components & Pages
- ✅ .env for environment variables
- ✅ db.json for mock data
- ✅ Responsive styling
- ✅ Git initialized
- ⏳ GitHub repository (create and push)
- ⏳ Recorded GIF demo

---

**Ready? Start with:** `npm install` then open two terminals for `npm run dev` and `npm run server`
