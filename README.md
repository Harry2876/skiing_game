# Go Skiing

<div align="center">

<img src="app/src/main/res/drawable/go_skiing.png" alt="Go Skiing app icon" width="180">

**A fast-paced Android skiing game built with Kotlin and Jetpack Compose.**

<img src="app/src/main/res/drawable/bg.jpg" alt="Snowy skiing background" width="260">

</div>

Go Skiing is a portrait-oriented mobile game where players guide a skier down a snowy course, collect coins, avoid obstacles, use tilt and gesture controls, and compete through locally stored rankings.

## Screenshots and Game Assets

| Player | Coins | Obstacle | Course |
|:---:|:---:|:---:|:---:|
| <img src="app/src/main/res/drawable/skiing_person.png" alt="Skier" width="130"> | <img src="app/src/main/res/drawable/coin.png" alt="Coin" width="90"> | <img src="app/src/main/res/drawable/obstacle.png" alt="Obstacle" width="90"> | <img src="app/src/main/res/drawable/trees.png" alt="Snowy trees" width="180"> |

## Features

- Tap to jump over hazards
- Tilt the phone to control the skiing speed
- Swipe downward to temporarily increase speed
- Swipe right to open a quit confirmation dialog
- Hold and press to activate invincibility while coins are available
- Collect coins and survive for as long as possible
- Save player names and game results locally
- View duration-sorted rankings
- Pause and resume the game and background music
- Play jump, coin, game-over, and looping background audio
- Vibrate on supported interactions
- Request media projection for screen recording

## How to Play

1. Enter a player name on the home screen.
2. Tap **Start Game**.
3. Tap the screen to jump.
4. Tilt the device to change your skiing pace.
5. Swipe down for a speed boost.
6. Long press to spend coins on short invincibility mode.
7. Swipe right to open the quit confirmation.
8. Avoid obstacles and collect coins for the highest ranking.

## Controls

| Action | Input |
|---|---|
| Jump | Tap |
| Change speed | Tilt device with the accelerometer |
| Speed boost | Swipe down |
| Quit prompt | Swipe right |
| Invincibility | Long press while coins remain |
| Pause/resume | Pause or play icon |

## Technology

- Kotlin
- Jetpack Compose and Material 3
- Android Navigation Compose
- DataStore Preferences
- Gson
- Media3 ExoPlayer
- Android Sensors API
- Android `SoundPool`
- Media Projection foreground service
- Gradle Kotlin DSL

## Requirements

- Android Studio with the Android SDK
- Android SDK 36
- Minimum Android version: Android 10 (API 29)
- JDK 17 or newer
- A device or emulator running Android 10+
- An accelerometer is recommended for tilt controls

## Run the App

### Android Studio

1. Clone the repository:

   ```bash
   git clone https://github.com/Harry2876/skiing_game.git
   cd skiing_game
