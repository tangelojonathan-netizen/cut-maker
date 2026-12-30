# One Person Cut Maker

Make a video that shows only the person you pick. It runs in your browser, and your videos never leave your device.

## Features

- Add one video or several
- Tap a face to choose your person, or add a clear photo to auto-pick them
- Finds the moments where they appear and crops to follow them
- Export in 9:16, 16:9, 1:1, 4:5 or 4:3
- Download one joined video, or the separate splits as a ZIP
- Three zoom levels, 720p or 1080p, sound on or off

## How to use

1. Open the site and add your videos (MP4 works best).
2. Tap **Scan videos**.
3. Pick the face. If the same person shows up twice, tap both.
4. Choose your ratios and zoom.
5. Tap **Find all their moments** and drop any wrong splits.
6. Tap **Make the video**, then use the download links.

## Tips

- Keep the screen on and the tab open. Exporting runs in real time, once for each ratio.
- Start with a short video, especially on a phone.
- In group shots, use **Tight** zoom. Someone close by can still appear.
- Face matching can miss or mix people up, so check the splits before exporting.

## Run it on GitHub Pages

1. Upload `index.html` to a public repository.
2. Go to **Settings > Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

## Built with

- [face-api](https://github.com/vladmandic/face-api) for face detection and matching
- [JSZip](https://stuk.github.io/jszip/) for the ZIP download

An internet connection is needed to load these tools.

## Note

Only use videos you have the right to edit, and credit the original creators when you post.
