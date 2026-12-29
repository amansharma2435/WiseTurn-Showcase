# WiseTurn

**An AI guidance app for Android, inspired by Chanakya's practical philosophy.**

Users describe a problem or a decision and talk it through with an AI guide that answers in the style of Chanakya. The app is built with Flutter and connects to its own Python backend.

> **Status:** In progress, being prepared for Google Play closed testing.
>
> Source code is private as this is a commercial product. A demo is available on request.

## Features

- **AI chat:** guidance from a Chanakya-style persona
- **Conversation modes:** Clarity, Discipline, Decision and Custom
- **Self-analysis**
- **Sign-in:** email and Google login through Firebase
- **Guest access:** try the app without an account

## Tech Stack

| Area | Technology |
|---|---|
| Mobile app | Flutter, Dart |
| Backend | Python, FastAPI |
| AI model | Sarvam AI |
| Authentication | Firebase Authentication, Google Sign-In |

## How It Works

1. The app sends the user's message and the selected mode to the backend.
2. The backend checks the rate limit and adds the persona instructions.
3. The backend calls Sarvam AI and returns the reply to the app.

## Engineering Highlights

- **API key kept on the server:** the app calls the backend, not the AI provider, so the key is not shipped inside the app.
- **Server-side persona:** instructions are set on the backend, so clients cannot replace them.
- **Rate limiting:** hourly and daily limits per client control misuse and API cost.
- **Input limits:** message length and message count are capped on every request.

## Next Steps

- Complete the new-user signup flow
- Google Play closed testing
- Subscriptions through Google Play Billing

## Author

**Aman Sharma**
B.Tech in Computer Science and Engineering, Amity University Punjab (2024-2028)
GitHub: [@amansharma2435](https://github.com/amansharma2435)
