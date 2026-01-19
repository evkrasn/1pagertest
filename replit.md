# Elena Krasnova - Personal Portfolio Website

## Overview
A personal branding one-page website for Elena Krasnova, a Chief Operating Officer (COO). The site follows a "Quiet Luxury" design philosophy with minimalism, elegance, and premium typography.

## Project Structure
```
/
├── server.js          # Express server serving static files
├── public/
│   ├── index.html     # Main HTML page
│   ├── styles.css     # CSS styling
│   └── script.js      # Client-side JavaScript
├── package.json       # Node.js dependencies
└── spec.md            # Original specification document
```

## Tech Stack
- **Runtime**: Node.js 20
- **Server**: Express 5
- **Frontend**: Vanilla HTML/CSS/JavaScript
- **Typography**: Google Fonts (Cormorant Garamond, Inter)

## Running the Project
- Development: `npm run dev` (runs on port 5000)
- Production: `npm start`

## Features
- Hero section with personal branding
- Profile/About section with expertise tags
- Key competencies grid
- Experience timeline with achievements
- Education listing
- Contact form with backend API endpoint

## API Endpoints
- `POST /api/contact` - Handles contact form submissions

## Design Notes
- Color scheme: Ivory background, charcoal text, muted gold accent
- Mobile-responsive layout
- Smooth scroll animations
- Fade-in effects on scroll
