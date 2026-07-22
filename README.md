# Spotify Clone

A front-end clone of the Spotify web player, built using **HTML**, **CSS**, and **vanilla JavaScript** — featuring a working music player with play/pause, track switching, and a live progress bar.

## 🔗 Live Preview
_Add your GitHub Pages / hosted link here (if deployed)._

## 📸 Preview

| Home — Popular & Recommended | Library — Recently Played |
|---|---|
| ![Spotify Clone Home](Screenshots/Screenshot%202026-07-22%20083403.png) | ![Spotify Clone Recently Played](Screenshots/Screenshot%202026-07-22%20083451.png) |

The bottom player bar stays active across both views, showing the currently playing track with live shuffle, previous, play/pause, next, and repeat controls.

## 🛠️ Built With
- **HTML5** – page structure and content
- **CSS3** – styling, layout, and responsiveness (Flexbox)
- **JavaScript (Vanilla)** – music playback logic and DOM interactivity
- **Font Awesome** – icons (play, pause, shuffle, repeat, etc.)
- **Google Fonts** – Montserrat typeface

## ✨ Features
- Spotify-style navbar with search bar, login/sign-up buttons, and app install prompt
- Sidebar with "Your Library" section and playlist/podcast creation prompts
- Three horizontally scrollable music sections: Popular Songs, Recommended Songs, and Recently Played
- Custom scroll buttons (❮ / ❯) for browsing each song row
- Hover-activated play button on each song card
- Functional audio player:
  - Play / pause toggle synced across song cards and the bottom player bar
  - Skip to next / previous track
  - Live progress bar that updates with playback and supports seeking
  - "Now playing" bar showing the current track's title, artist, and cover art
- Auto-plays the next song when the current one ends

## 📂 Project Structure
```
Spotify-Clone/
│
├── index.html      # Main HTML file
├── style.css        # Stylesheet
├── script.js         # Music player logic
└── Audio/            # Song files (1.mp3, 2.mp3, ... referenced by script.js)
```

## 🚀 Getting Started

To run this project locally:

1. Clone the repository
   ```bash
   git clone https://github.com/definetlyNot22/Spotify-Clone.git
   ```
2. Navigate into the project folder
   ```bash
   cd Spotify-Clone
   ```
3. Add your own audio files inside an `Audio/` folder, named `1.mp3` through `18.mp3` to match `script.js`
4. Open `index.html` in your browser

No build tools or dependencies required — it's pure HTML/CSS/JS. Song artwork is pulled from external image URLs, so an internet connection is needed to view thumbnails.

## 📌 Notes
This project is for **educational purposes only**, built to practice front-end development and JavaScript DOM manipulation skills. Spotify branding, name, and design are property of Spotify AB — this is an unofficial fan-made clone with no affiliation. Audio files are not included in this repository due to copyright; you'll need to supply your own.

## 👤 Author
**Nilanshu Tiwary**
GitHub: [@definetlyNot22](https://github.com/definetlyNot22)

## 📄 License
This project is open source and available for learning purposes.
