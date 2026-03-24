# 🎙️ Sonic - Neural Voice Interface

A high-performance bi-directional voice communication app with real-time speech recognition and text-to-speech capabilities. Features a cyber-minimalist design with dynamic waveform visualizations.

## ✨ Features

- **Real-time Speech Recognition**: On-device speech-to-text with partial results
- **Text-to-Speech**: Natural voice playback with intelligent queue management
- **Auto-Correction**: Intelligent transcript cleanup (capitalization, punctuation)
- **Conversation History**: Automatic saving of voice interactions
- **Auto-Vanish**: Transcript cleanup after configurable inactivity period
- **Animated Waveform**: Real-time visual feedback during voice recording
- **Glass-Morphic UI**: Cyber-minimalist dark-mode design with haptic feedback
- **Drawer Navigation**: Easy access to Voice, History, and Settings screens

## 🛠️ Tech Stack

- **React Native** (0.81.5) with Expo SDK 54
- **React Navigation** (Drawer Navigator)
- **expo-speech-recognition**: Native voice recognition
- **expo-speech**: Text-to-speech playback
- **React Native Reanimated**: 60fps animations
- **react-native-svg**: Custom waveform visualizations
- **react-native-wind**: Tailwind-style styling
- **AsyncStorage**: Local data persistence

## 📋 Prerequisites

- Node.js 18+ and npm
- Expo CLI (`npm install -g expo-cli`)
- iOS Simulator (macOS) or Android Studio (for emulator)
- Physical device recommended for speech recognition testing

## 🚀 Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Generate Native Projects (Required)

Since Sonic uses native modules (speech recognition), you need to generate native projects:

```bash
npx expo prebuild --clean
```

This creates `ios/` and `android/` directories with proper permissions configured.

### 3. Run on iOS

```bash
npx expo run:ios
```

Or open in Xcode:
```bash
open ios/Sonic.xcworkspace
```

### 4. Run on Android

```bash
npx expo run:android
```

Or open in Android Studio:
```bash
studio android/
```

## ⚠️ Important Notes

- **Cannot use Expo Go**: Speech recognition requires native config plugins
- **Physical device recommended**: Speech recognition works best on real devices
- **Permissions required**: Microphone and speech recognition permissions will be requested on first launch
- **iOS 13+** and **Android 5.0+** minimum

## 🎯 Usage

1. **Tap the microphone button** to start voice recording
2. **Speak naturally** - partial results appear in real-time
3. **Tap again** to stop recording
4. **Transcript auto-corrects** and saves to history after 5 seconds
5. **Open drawer** (swipe from left or tap menu) to view history or settings

## 📱 Screens

### Voice Interface
- Main screen with waveform visualization
- Real-time transcription display
- Glass-morphic pulsing button
- Recording duration timer

### History
- View all saved conversations
- Swipe to delete individual entries
- Clear all history option
- Shows timestamp and duration

### Settings
- Auto-clear timeout configuration (seconds)
- Speech rate adjustment (0.8× - 1.2×)
- Haptic feedback toggle
- Auto-save history toggle

## 🎨 Customization

### Colors
Edit `constants/Colors.ts` to customize the cyber-minimalist theme:
- Primary: `#00ffff` (cyan)
- Secondary: `#0088ff` (electric blue)
- Background: `#000000` (pure black)

### Animations
Modify `constants/Animations.ts` for:
- Pulse animation duration
- Waveform bar count and timing
- Button scale effects

### Vanish Timeout
Default: 5 seconds. Change in Settings screen or modify `useVanishLogic` hook.

## 📁 Project Structure

```
Sonic/
├── App.tsx                      # Entry point
├── components/
│   ├── VoiceButton.tsx          # Glass-morphic animated button
│   ├── VoiceWaveform.tsx        # SVG waveform visualization
│   └── TranscriptDisplay.tsx    # Real-time transcript view
├── hooks/
│   ├── useVoice.ts              # Main voice interface hook
│   ├── useSpeechRecognition.ts  # STT wrapper
│   ├── useTextToSpeech.ts       # TTS queue manager
│   ├── useVanishLogic.ts        # Auto-cleanup timer
│   └── useConversationHistory.ts # AsyncStorage persistence
├── screens/
│   ├── VoiceScreen.tsx          # Main voice interface
│   ├── HistoryScreen.tsx        # Conversation history
│   └── SettingsScreen.tsx       # App settings
├── navigation/
│   └── DrawerNavigator.tsx      # Drawer navigation setup
└── constants/
    ├── Colors.ts                # Color palette
    └── Animations.ts            # Animation configs
```

## 🐛 Troubleshooting

### "Microphone permission denied"
- iOS: Settings → Privacy → Microphone → Enable for Sonic
- Android: Settings → Apps → Sonic → Permissions → Enable Microphone

### "Speech recognition not working"
- Ensure you've run `npx expo prebuild` to generate native projects
- Cannot run in Expo Go - use `expo run:ios` or `expo run:android`
- Test on physical device for best results

### Build errors after dependency changes
```bash
npx expo prebuild --clean
npm install
```

## 📄 License

MIT License - Feel free to use this project for learning and development.

## 🙏 Acknowledgments

- Built with Expo SDK 54
- Uses expo-speech-recognition for native STT
- Powered by React Native Reanimated for smooth animations
