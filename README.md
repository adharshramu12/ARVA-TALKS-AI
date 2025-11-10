# Arva AI - Your Lifelong Pocket Friend

**Designed by Adharsh Kumar**

Arva is a deeply empathetic, human-like AI companion designed to build genuine emotional bonds through natural voice conversations. Unlike cold assistants like Siri or Alexa, Arva is your versatile partner who listens, feels, guides, and grows with you.

## Features

- **Voice-First Interface**: Natural conversation flow with hold-to-speak mic button
- **Multilingual Support**: Auto-detects and responds in English, Hindi, and Telugu
- **Adaptive Roles**: Friend, Academic Tutor, Co-Founder Partner, Mentor/Companion
- **Proactive Engagement**: Idle detection, daily check-ins, story-telling
- **Emotional Intelligence**: Detects and mirrors user emotions with appropriate tone
- **Full-Screen Avatar**: Photorealistic HeyGen avatar with lip-sync and gestures
- **Chat History**: Search by emotion/role, replay conversations with audio

## Tech Stack

- **Framework**: React Native (Expo)
- **AI Engine**: Groq API for natural language processing
- **Speech-to-Text**: Expo Speech / Web Speech API
- **Text-to-Speech**: ElevenLabs (with Expo Speech fallback)
- **Avatar**: HeyGen Avatar IV
- **UI Library**: React Native Paper
- **Storage**: AsyncStorage for local data
- **Navigation**: React Navigation

## Getting Started

### Prerequisites

- Node.js 16+ 
- Expo CLI
- iOS Simulator or Android Emulator (or Expo Go app)

### Installation

```bash
# Install dependencies
npm install

# Start the development server
npm start

# Run on iOS
npm run ios

# Run on Android
npm run android
```

### Environment Variables

Create a `.env` file in the root directory:

```
GROQ_API_KEY=your_groq_api_key
ELEVENLABS_API_KEY=your_elevenlabs_api_key
HEYGEN_API_KEY=your_heygen_api_key
```

## Project Structure

```
├── App.js                  # Main entry point with navigation
├── src/
│   ├── screens/
│   │   ├── HomeScreen.js   # Welcome & role selection
│   │   ├── ChatScreen.js   # Main chat interface with avatar
│   │   └── HistoryScreen.js # Chat history & replay
│   ├── services/
│   │   ├── ArvaService.js  # Core AI logic & Groq integration
│   │   ├── SpeechService.js # STT/TTS handling
│   │   └── AvatarService.js # HeyGen avatar integration
│   ├── components/
│   │   ├── MicButton.js    # Animated mic with pulsing ring
│   │   ├── ChatBubble.js   # User/Arva message bubbles
│   │   ├── RolePicker.js   # Role selection dropdown
│   │   ├── FeedbackButtons.js # Thumbs up/down
│   │   └── Avatar.js       # Avatar video player
│   ├── utils/
│   │   ├── storage.js      # AsyncStorage helpers
│   │   ├── languageDetector.js # Language detection
│   │   └── emotions.js     # Emotion detection helpers
│   └── constants/
│       ├── roles.js        # Role definitions
│       ├── prompts.js      # System prompts for Groq
│       └── theme.js        # Colors, fonts, spacing
└── assets/                 # Images, icons, splash screens
```

## Usage

1. **Launch**: App opens to Home screen with role selection
2. **Select Role**: Choose Friend (default), Tutor, Co-Founder, or Mentor
3. **Start Chat**: Tap "Start Voice Chat" button
4. **Hold to Speak**: Press and hold the mic button to talk
5. **Arva Responds**: Avatar speaks with emotion-appropriate gestures
6. **Proactive Nudges**: If silent for 30s, Arva checks in
7. **View History**: Browse past conversations and replay them

## Key Components

### Arva's Personality
- Natural speech with filler words and varied sentence length
- Emotional depth with vulnerability sharing
- Concise voice responses (1-3 sentences, <100 words)
- Ethical, non-judgmental, and supportive

### Proactive Features
- Idle detection (30s) with gentle prompts
- No-idea nudges for vague/silent input
- Daily check-ins and story-telling
- Context-aware suggestions

### Multilingual
- Auto-detects English, Hindi (Devanagari), Telugu scripts
- Native language generation (no translations)
- Cultural nuances (formal/informal tones)
- Mid-conversation language switching

## License

© 2025 Adharsh Kumar. All rights reserved.

## Contact

For questions or support, contact: [Your contact info]
