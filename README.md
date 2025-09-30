# Weather PWA 🌤️

A modern Progressive Web App for weather forecasting with offline support.

## 🚀 Tech Stack
- [Next.js 14](https://nextjs.org/) + TypeScript  
- [Tailwind CSS](https://tailwindcss.com/)  
- OpenWeatherMap API  
- Service Worker for offline caching  

## ✨ Features
- Real-time weather & 24h forecast  
- GPS location & city search  
- Offline mode with cached data  
- Installable PWA (mobile & desktop)  
- Responsive UI with modern components  
- Error fallback with demo data  

## ⚙️ Setup
1. Clone repo & install dependencies:
   ```bash
   git clone <repo_url>
   cd weather-pwa
   npm install
````

2. Create `.env.local` and add your API key:

   ```bash
   NEXT_PUBLIC_WEATHER_API_KEY=your_api_key_here
   ```
3. Start dev server:

   ```bash
   npm run dev
   ```

Open [http://localhost:3000](http://localhost:3000) to view the app.

## 🚢 Deployment

Optimized for [Vercel](https://vercel.com/) but works with any Next.js hosting.

