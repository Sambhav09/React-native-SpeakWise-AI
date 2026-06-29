# 🗣️ SpeakWise AI

An AI-powered language learning mobile application that helps users improve their speaking skills through real-time voice conversations with an intelligent virtual tutor.

Built with **React Native** and **Expo**, SpeakWise AI delivers an interactive learning experience where users can practice conversations, receive instant AI responses, and improve pronunciation and communication skills in a natural way.

---

## 📱 Features

* 🔐 Secure authentication with Email and Social Login using Clerk
* 🌍 Personalized onboarding with language and learning goal selection
* 🎙️ Real-time AI voice conversations
* 🤖 AI-powered language tutor for interactive speaking practice
* 📚 Structured lesson interface for guided learning
* ⚡ Fast and responsive cross-platform mobile application
* 🎨 Modern UI built using NativeWind
* 📊 User analytics with PostHog
* 🧠 Global state management using Zustand

---

## 🚀 Tech Stack

* React Native
* Expo
* TypeScript
* Expo Router
* NativeWind
* Zustand
* Clerk Authentication
* Stream Voice SDK
* PostHog
* OpenAI API

---

## 📂 Project Structure

```
app/
│
├── (auth)/
├── (tabs)/
├── lesson/
├── profile/
├── onboarding/
│
components/
hooks/
services/
store/
constants/
types/
assets/
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/speakwise-ai.git

cd speakwise-ai
```

### Install dependencies

```bash
npm install
```

### Create Environment Variables

Create a `.env` file in the root directory.

```env
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=

STREAM_API_KEY=
STREAM_API_SECRET=

POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=

OPENAI_API_KEY=

VISION_AGENT_URL=http://localhost:8000
```

Replace the placeholder values with your own API keys.

---

## ▶️ Running the Project

Start the Expo development server.

```bash
npx expo start
```

Run on:

* Android Emulator
* iOS Simulator
* Expo Go
* Web

---

## 🏗️ Architecture

```
User

      │

      ▼

React Native App

      │

      ▼

Authentication (Clerk)

      │

      ▼

Stream Voice SDK

      │

      ▼

AI Voice Agent

      │

      ▼

OpenAI

      │

      ▼

Real-Time Voice Response

      │

      ▼

User
```

---

## 📸 Screens

* Splash Screen
* Authentication
* Onboarding
* Home Dashboard
* Lesson Screen
* AI Conversation Screen
* User Profile

---

## 🎯 Future Improvements

* Daily learning streaks
* Vocabulary flashcards
* Pronunciation scoring
* Progress tracking dashboard
* Leaderboards
* Push notifications
* Offline lesson support
* Multiple AI tutor personalities

---

## 💡 What I Learned

While building SpeakWise AI, I gained hands-on experience with:

* Building cross-platform mobile applications using React Native
* Managing application state with Zustand
* Implementing secure authentication using Clerk
* Integrating real-time voice communication
* Working with AI-powered conversational experiences
* Designing scalable project architecture
* Creating responsive mobile interfaces using NativeWind

---
