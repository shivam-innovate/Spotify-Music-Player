# Spotify Music Player

A responsive, Spotify-inspired web music player built with **HTML, CSS, and JavaScript**. Browse music collections, select songs, and control playback through a clean dark-themed interface.

> This is a personal frontend project inspired by Spotify. It is not an official Spotify product and does not connect to Spotify accounts or services.

## Features

- **Music collections:** Browse playlists such as Bollywood Hits, Trending Songs, Arijit Singh Hits, Lofi, Bhojpuri, 90's Hits, and more.
- **Dynamic playlist cards:** Playlist titles, descriptions, and cover images are loaded from each collection's `info.json` and `cover.jpg`.
- **Song library:** Displays the available MP3 files for the selected collection.
- **Audio playback:** Play and pause the selected track.
- **Track navigation:** Move to the previous or next song in the current playlist.
- **Seek bar:** View playback progress and jump to a selected position in a song.
- **Volume controls:** Adjust the volume or mute/unmute playback.
- **Responsive layout:** Includes a collapsible sidebar for smaller screens.
- **Time display:** Shows the current playback time and total track duration.

## Technologies Used

- **HTML5** – Structures the music player interface.
- **CSS3** – Provides the dark theme, layout, styling, hover effects, and responsive design.
- **JavaScript (Vanilla)** – Loads playlists and tracks, handles user interactions, and controls audio playback.
- **HTML Audio API** – Plays local MP3 audio files.
- **Font Awesome** – Provides interface icons.
- **Google Fonts (Roboto)** – Used for typography.

## Project Structure

```text
Spotify/
│
├── Index.html
├── Style.css
├── utility.css
├── Script.js
│
├── icon/
│   ├── close.svg
│   ├── favicon.ico
│   ├── hamburger.svg
│   ├── home.svg
│   ├── logo.svg
│   ├── music.svg
│   ├── mute.svg
│   ├── nextsong.svg
│   ├── pause.svg
│   ├── play.svg
│   ├── playlist.svg
│   ├── prevsong.svg
│   └── volume.svg
│
└── songs/
    ├── 90's/
    ├── Angry/
    ├── Arijit/
    ├── Bhojpuri/
    ├── Bollywood/
    ├── Hits/
    ├── Lofi/
    ├── Music/
    ├── Sleep/
    └── Trending/
```

Each playlist folder contains its MP3 files, a `cover.jpg` image, and an `info.json` file with the playlist title and description.

## How to Run the Project

The JavaScript loads songs and playlist folders using `fetch()` from a local server. Therefore, **do not open `Index.html` directly using `file://`**.

### Option 1: Run with VS Code Live Server

1. Extract or open the project folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already installed.
3. Open `Index.html`.
4. Right-click inside the file and select **Open with Live Server**.
5. The project will open in your browser.

**Important:** The current `Script.js` uses the address `http://127.0.0.1:3000` for loading playlist folders and songs. Live Server commonly uses a different port (such as `5500`), so the project will not work correctly unless the server and the URLs in `Script.js` match.

### Option 2: Run on port 3000

If you have Node.js installed, open the project folder in the VS Code terminal and run:

```bash
npx http-server . -p 3000
```

If prompted, allow the package to run. Then open:

```text
http://127.0.0.1:3000/Index.html
```

If `http-server` is not available, you can install it with:

```bash
npm install -g http-server
```

The server must expose the project directory so that `/songs/` and its subfolders can be accessed by the browser.

## How It Works

1. The player loads the default **Hits** playlist when the page starts.
2. JavaScript requests the `/songs/` directory and identifies the available playlist folders.
3. For each playlist, it reads `info.json` and displays the playlist title, description, and cover image.
4. When a playlist is selected, its MP3 files are loaded into the library.
5. Selecting a song sets the audio source and starts playback.
6. The player controls update playback, progress, track navigation, and volume.

## Customizing Playlists

To add another playlist:

1. Create a new folder inside `songs/`.
2. Add the playlist's `.mp3` files to that folder.
3. Add a `cover.jpg` image.
4. Add an `info.json` file in this format:

```json
{
  "title": "My Playlist",
  "description": "A collection of my favourite songs."
}
```

The playlist can then be discovered by the player when the local server provides directory listings.

## Current Project Notes

- This project uses local MP3 files; it does not stream music from Spotify.
- The current code expects the local server at `http://127.0.0.1:3000`.
- Playlist discovery depends on the server returning browsable directory listings for `/songs/`.
- The Sign up, Log in, Home, and Search elements are part of the interface; account authentication and search functionality are not implemented in the current JavaScript.
- Playlist playback starts with the first track when a playlist card is selected.

## Future Improvements

- Add working search functionality.
- Implement repeat and shuffle options.
- Add automatic playback of the next track when a song ends.
- Save favourite songs and recently played tracks.
- Add user authentication and personalized playlists.
- Improve accessibility with keyboard controls and clearer labels.

## Author

**Shivam Agrahari**

---

If you like this project, feel free to explore the code and improve it.
