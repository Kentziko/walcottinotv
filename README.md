# Walcottinotv - Fullstack (Ready for GitHub)

This repo contains:
- server/ (Express backend) - fetches RSS feeds and serves /api/news
- client/ (Vite React frontend) - fetches /api/news and displays content

## Local run
1. Start server
cd server
npm install
npm start

2. Start client
cd client
npm install
npm run dev

## Deploying to Render
- Push repo to GitHub
- Create Render web service and set build command to 'cd client && npm install && npm run build'
- Set start command to 'node server/index.js'
