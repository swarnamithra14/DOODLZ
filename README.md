# 🎨 Doodlz

A real-time multiplayer drawing and guessing game. One player draws a secret word, everyone else races to guess it. Faster guesses score more.

**Live demo:** <!-- add your deployed link here -->

<!-- Add a screenshot or a short GIF of a game in progress here:
![Doodlz gameplay](docs/gameplay.gif) -->

## Features

- **Rooms with short codes** like `DOOD42`. Up to 8 players per room.
- **Live drawing canvas** (HTML5 Canvas) with 10 colours, 4 brush sizes, eraser, undo and clear. Strokes appear on every player's screen as they are drawn.
- **Guess feed with smart feedback.** Guesses are normalised, and a guess one typo away from the answer triggers a "very close!" message using Levenshtein edit distance.
- **Scoring that rewards speed.** Base points plus a time bonus, with extra points for the first and second correct guessers. The drawer earns points for every correct guess.
- **3 rounds**, with every player taking a turn as drawer in each round.
- **Secret word protection.** The word is stored in a protected Firestore document that only the drawer and the host can read.
- **Offline simulator mode.** Without Firebase credentials the app runs locally with bot players, so you can try the game without any backend.
- Responsive layout for phones and desktops.

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 19, Vite, lucide-react |
| Drawing | HTML5 Canvas with pointer events |
| Auth | Firebase Authentication (anonymous sign-in) |
| Database / real-time sync | Cloud Firestore (`onSnapshot` listeners) |
| Access control | Firestore Security Rules (`firestore.rules`) |
| Testing / linting | Vitest, Oxlint |
| Hosting | Firebase Hosting, Vercel |

## How it works

There is no custom backend server. The React app talks to Firestore directly through the Firebase SDK, and one player, the **host**, acts as the game's authority:

- The host picks each word, stores it in `rooms/{code}/secret/currentRound`, runs the 60-second timer, and judges guesses.
- Every other client listens to Firestore and renders what it receives.

```
Browser (React)
   |  calls service functions
   v
services/ ──Firebase SDK──> Firebase Auth (anonymous uid)
                      └──> Firestore  (rooms, players, strokes, guesses, secret)
   ^                              |
   └────── onSnapshot updates ────┘
```

### Firestore data model

```
rooms/{roomCode}                 status, hostId, currentRound, currentDrawerId,
                                 currentHint, timeLeft, correctGuesserIds, ...
  players/{uid}                  name, avatar, isHost, score
  strokes/{strokeId}             color, size, isEraser, points[]
  guesses/{messageId}            type, senderId, text, timestamps
  secret/currentRound            word, category, drawerId   (drawer + host only)
```

Scores and the correct-guesser list are updated with Firestore's atomic `increment` and `arrayUnion`, so simultaneous updates are not lost.

### Project structure

```
src/
  App.jsx             top-level state and screen switching
  pages/              Home, Lobby, GameRoom, Results
  components/         DrawingCanvas, GuessPanel, Scoreboard, modals
  game/               wordUtils.js (words, hints, edit distance), scoring.js, botAI.js
  services/           firebase.js, roomService.js, gameService.js
  utils/roomCode.js   room code and name validation
```

Game rules live in pure functions under `src/game/` with tests next to them. All database access is in `src/services/`.

## Getting started

**Requirements:** Node.js 18+ and a Firebase project (optional for offline mode).

```bash
git clone https://github.com/swarnamithra14/DOODLZ.git
cd DOODLZ
npm install
npm run dev
```

Without any configuration, the app starts in offline simulator mode.

### Enable multiplayer with Firebase

1. Create a Firebase project and a Firestore database.
2. In **Authentication → Sign-in method**, enable **Anonymous**.
3. Copy `.env.example` to `.env.local` and fill in your project's values.
4. Publish the security rules from `firestore.rules`.

Full steps are in [FIREBASE_SETUP.md](FIREBASE_SETUP.md). Deployment steps are in [DEPLOYMENT.md](DEPLOYMENT.md).

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm test` | Run the Vitest test suite |
| `npm run lint` | Lint with Oxlint |
| `npm run build` | Production build |
| `npm run build:check` | Run tests, then build |
| `npm run deploy:firebase` | Build and deploy to Firebase Hosting |

## Scoring

- Correct guess: `200` base + up to `300` time bonus (scaled by time remaining of 60 seconds)
- First correct guesser: `+100`. Second: `+50`.
- Drawer: `+75` for each player who guesses correctly.

## Known limitations and future work

- **The host is a single point of failure.** If the host leaves, the timer and scoring stop. Fix: host migration, or moving the game loop to Cloud Functions.
- **Scoring is decided in the host's browser,** so it trusts the client. Fix: validate guesses and award points server-side.
- **Room capacity is checked with a read followed by a write,** so two players joining at the same instant could exceed the limit. Fix: use a Firestore transaction.
- **Room codes come from a small space** (8 prefixes × 90 numbers). Fix: longer random codes with a collision check.
- Planned: richer word lists and categories, custom round settings, spectator model.
