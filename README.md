# Random Quote Generator - React App

A React application that displays random quotes and allows users to filter by categories and add new quotes. It uses JSON Server for prototyping the backend API.

## Features

- Display random quotes with filtering by category
- Categories: Sweet, Funny, Dark, and Sarcastic
- Add new quotes to the database
- Responsive design with modern UI
- Uses React Router for navigation
- Connects to JSON Server for API mock

## Tech Stack

- **React 19.2** - UI library
- **Vite** - Build tool and dev server
- **React Router DOM 7.13** - Client-side routing
- **JSON Server 1.0** - Mock REST API

## Project Structure

```
src/
├── api/
│   └── quoteService.js      # API service layer
├── components/
│   ├── Navbar.jsx           # Navigation component
│   ├── QuoteCard.jsx        # Quote display component
│   ├── FilterBar.jsx        # Category filter component
│   └── AddQuoteForm.jsx     # Form to add quotes
├── pages/
│   ├── Home.jsx             # Main quotes dashboard
│   └── AddQuote.jsx         # Add quote page
├── App.jsx                  # App routing setup
├── main.jsx                 # React entry point
└── index.css                # Global styles

db.json                       # Mock database
.env                         # Environment variables
```

## Installation

1. Install dependencies:
```bash
npm install
```

2. Install JSON Server globally (if not already installed):
```bash
npm install -g json-server
```

## Running the Application

### Terminal 1 - Start the React Dev Server:
```bash
npm run dev
```
Opens at http://localhost:5173

### Terminal 2 - Start the API Mock Server:
```bash
npm run server
```
Runs at http://localhost:3000

## Available Scripts

- `npm run dev` - Start Vite development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run server` - Start JSON Server for API

## API Endpoints

- `GET /quotes` - Get all quotes
- `GET /quotes?category={category}` - Get quotes by category
- `POST /quotes` - Add a new quote

## Usage

1. The Home page displays a random quote
2. Use filter buttons to view quotes by category
3. Click "Get Another Quote" to see a different quote
4. Navigate to "Add Quote" to add a new quote to the database

## Learning Objectives

✓ Understand how to connect a ReactJS application to a web API
✓ Gain experience using JSON Server for prototyping applications
✓ Develop skills in following technical documentation and code examples
✓ Learn how to create and manage a GitHub repository effectively
✓ Enhance ability to present work through recorded GIFs

## Author

REBLANDO, JJOSE
Section: 32A1
