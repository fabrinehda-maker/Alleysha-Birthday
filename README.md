# For Alleysha, with love ♡

An elegant romantic birthday website for **Alleysha**, built with plain HTML, CSS, and JavaScript. Designed for GitHub Pages static hosting.

## Included
- Elegant blush-pink / peony-inspired design
- English + Indonesian birthday message
- Interactive envelope letter
- Live countdown to 7 December 2026 (Jakarta time)
- Birthday music player
- Pre-written birthday wishes from friends and family
- Floating peony petals
- Responsive layout for mobile and desktop

## Personalize the greetings
Open `index.html` and find `const wishes=[...]`. Replace the sample greetings with real messages. Duplicate an object to add more:
```js
{from:"Your cousin",message:"Happy birthday! Wishing you a beautiful year ahead."}
```
You can use a nickname or relationship for the `from` label.

## Add birthday music
A music file is not bundled because the song choice and usage rights belong to you.

1. Choose an MP3 you have permission to use.
2. Name it exactly `birthday-song.mp3`.
3. Upload it into the `assets` folder (included with `.gitkeep`).
4. Visitors can tap the music button at the bottom-right to play or pause. Browsers generally block autoplay with sound.

## Publish on GitHub Pages
1. Sign in to GitHub and create a **Public** repository, e.g. `for-alleysha`.
2. Extract this ZIP file.
3. Upload `index.html`, `README.md`, and the `assets` folder to the repository root (not inside another nested folder).
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Choose branch `main` and folder `/(root)`, then click **Save**.
7. Wait a minute or two for deployment. The public URL will look like:
   `https://YOUR-USERNAME.github.io/for-alleysha/`

Anyone with the link can visit the website. Do not put private information in the public repository.
