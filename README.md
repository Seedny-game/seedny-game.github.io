# Seedny · صيدني

A party guessing game for 2 to 6 players. One big screen runs the game; players scan its QR code and play from their own phone's browser. No accounts or app needed.

- Each player is secretly dealt a coloured shape (red, blue or green; square, circle or triangle). Only their own phone shows it.
- A wheel picks who guesses first. On your turn, guess an opponent's symbol: right and they're out, wrong twice and you're out.
- The last player standing wins.
- English or Arabic (chosen by the host), light or dark mode on every device.

## How it works

The site is static (GitHub Pages). The big screen and the phones talk through free public MQTT relays over secure WebSockets (EMQX, HiveMQ and Mosquitto test brokers, with automatic fallback), using [MQTT.js](https://github.com/mqttjs/MQTT.js) (MIT licence, bundled as `mqtt.min.js`). The big screen holds the game. Each phone signs its messages with its own key, and each secret symbol is encrypted so only its own phone can read it.

Only the admin link can run the big screen. Everyone else who opens the site can only join a game with the code shown on the big screen.
