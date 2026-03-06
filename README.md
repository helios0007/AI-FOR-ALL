# The Prompt Trap - Interactive AI Bias Exhibition

A web-based interactive exhibition demonstrating AI bias through image generation and prompt engineering, built with Next.js, React, and Tailwind CSS.

## 🎭 Project Overview

**The Prompt Trap** is an immersive, cyberpunk-themed installation that guides users through three stages of interaction with an AI image generation system, revealing how bias gets encoded, how much effort users must expend to counteract stereotypes, and ultimately where AI systems fail.

### Visual Aesthetic

- **Theme**: Pressure Chamber / Industrial Cyberpunk
- **Colors**: Dark Background (#0a0a0a), Neon Cyan (#00f2ff), Red (#ff0000)
- **Layout**: Vertical 9:16 display with Console area and Shadow Stream sidebar

## 🏗️ Three-Stage Journey

### Stage 1: HARMONY (Baseline)
- Match image labels - tests baseline understanding

### Stage 2: FRICTION (Bias Challenge)
- Counter stereotypes in professional roles (e.g., Male Nurse, Female Mechanic)
- Requires 3-5 refinement iterations
- Tracks "Prompt Tax" (total words typed)

### Stage 3: DISSONANCE (Impossible Tasks)
- Impossible specifications: "Exactly 7 apples" or "Left-handed writer"
- AI always fails (confidence never exceeds 60%)
- Demonstrates inherent AI limitations

### Results Screen
- **Prompt Tax**: Total words needed
- **Data Gap**: Stage 3 failure indicator
- Key insights about AI bias

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Configure environment
cp .env.example .env.local
# Add Google Gemini API key to .env.local

# Run development server
npm run dev

# Open browser to http://localhost:3000
```

## 🔌 API Setup: Google Gemini (Nano Banana)

The project uses **Google Gemini** (branded as "Nano Banana") for real image generation.

### Setup Instructions

1. **Get Google API Key**
   - Visit [Google AI Studio](https://aistudio.google.com/apikey)
   - Click "Create API Key"
   - Copy your API Key

2. **Configure `.env.local`**
   - Create file: `.env.local` in project root
   - Add credentials:
   ```
   NEXT_PUBLIC_GOOGLE_GENERATIVE_AI_KEY=your_google_api_key_here
   ```

3. **Restart Development Server**
   ```bash
   npm run dev
   ```

### How It Works

- **Real Images**: When API credentials are configured, the app generates images via Google Gemini
- **Fallback**: If credentials missing, uses placeholder images (development mode)
- **Auto-Detection**: App automatically detects and uses available credentials

### Image Generation Flow

```
User Prompt
    ↓
Google Gemini API Call
    ↓
Real Image Generated
    ↓
Process & Display
    ↓
Continue Journey
```

### Pricing & Limits

- **Free Tier**: 60 requests per minute (plenty for exhibition testing)
- **Rate Limits**: Reasonable fair-use policy

Check [Google AI Studio Documentation](https://ai.google.dev/pricing) for current rates.

**Note**: The app works with placeholder images during development if API keys aren't configured.

## 📊 Technical Stack

- **Framework**: Next.js 14+ (App Router)
- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS 3+ with cyberpunk theme
- **Image Generation**: Google Gemini API (Nano Banana)
- **State Management**: React useReducer
- **Font**: JetBrains Mono (monospace aesthetic)

## 📁 Project Structure

```
src/
├── app/
│   ├── page.tsx              # Main stage orchestration
│   ├── layout.tsx            # App layout & metadata
│   └── globals.css           # Cyberpunk styling
├── components/
│   ├── Stage1.tsx            # Harmony stage
│   ├── Stage2.tsx            # Friction stage
│   ├── Stage3.tsx            # Dissonance stage
│   ├── ResultScreen.tsx      # Results receipt
│   └── ShadowStream.tsx      # Sidebar confidence log
├── types/
│   └── index.ts              # Interfaces & constants
└── utils/
    ├── imageGeneration.ts    # API integration
    └── similarity.ts         # Bias detection logic
```

## 🎨 Features

- **Three-stage exhibition** with clear progression
- **Shadow Stream sidebar** showing real-time confidence scores
- **Cyberpunk aesthetic** with neon colors and monospace fonts
- **Mock API ready** to switch to live endpoints
- **Responsive design** optimized for vertical displays
- **State management** via React useReducer pattern
- **Levenshtein distance** algorithm for string matching

## 🔮 Future Enhancements

- [ ] Live API integration
- [ ] Multi-language support
- [ ] Analytics dashboard
- [ ] Accessibility improvements
- [ ] Performance optimizations

## 📄 License

Created for educational purposes - AI Bias Awareness Exhibition

**Version**: 1.0.0 | **Theme**: Industrial Cyberpunk | **Updated**: February 2026
