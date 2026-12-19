# Seedny · صيدني

A party guessing game for 2 to 6 players. One big screen runs the game; players scan its QR code and play from their own phone's browser. No accounts or app needed.

- Each player is secretly dealt a coloured shape (red, blue or green; square, circle or triangle). Only their own phone shows it.
- A wheel picks who guesses first. On your turn, guess an opponent's symbol: right and they're out, wrong twice and you're out.
- The last player standing wins.
- English or Arabic (chosen by the host), light or dark mode on every device.

## How it works

The site is static (GitHub Pages). Phones connect directly to the big screen over WebRTC using [PeerJS](https://peerjs.com) (MIT licence, bundled as `peerjs.min.js`) and its free public connection service. The big screen holds the game and the secret symbols, and sends each phone only its own symbol.

Only the admin link can run the big screen. Everyone else who opens the site can only join a game with the code shown on the big screen.
