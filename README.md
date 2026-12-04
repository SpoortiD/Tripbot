# TripBot – AI-Powered Travel Planning and Recommendation System

## Project Overview

TripBot is an AI-powered travel planning application that helps users create personalized travel plans, explore destinations, get travel recommendations, Assistant Chat and search for flight information.

## Key Features

- AI-powered travel plan generation.
- Personalized travel recommendations.
- AI Travel Assistant Chat.
- Destination exploration.
- Flight information search.
- Frontend settings to configure API keys.

## Technologies Used

- **Frontend:** React, TypeScript, Vite
- **Styling:** CSS
- **AI Integration:** Google Gemini API (model: "gemini-3.5-flash-lite")
- **Flight Search:** SerpAPI

## Installation and Setup

1. Create a `.env` file in the project root and add the required environment variables, if your project uses them:
   ```env
   VITE_GEMINI_API_KEY=your_gemini_api_key
   VITE_SERPAPI_KEY=your_serpapi_key
   ```
   
2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the application:
   ```bash
   npm run dev
   ```

4. Open the local URL displayed in the terminal. Go to **Frontend Settings**, enter your Google Gemini API Key and SerpAPI Key, and save them to configure AI travel assistance and flight search.

## Future Enhancements

- Hotel recommendations and booking.
- Weather information for destinations.
- Improved flight search.
- More personalized travel planning.

**Project Type:** AI-Powered Web Application
**Domain:** Travel and Tourism
