# Cardio Care Backend

This is the API behind [Cardio Care](https://github.com/rishabh772744/ECG_APP), a portable ECG monitor with a companion mobile app that we built as our B.Tech minor project at Manipal University Jaipur in 2021 (graded A+).

**Demo video:** https://youtu.be/jHHniasFbH8

The ECG device sends its sensor readings straight to a ThingSpeak channel, and the app reads them from there. This service handles everything else: phone-number sign-in, user profiles and emergency contacts.

## How it fits together

```mermaid
flowchart LR
    A["ECG device<br/>ESP32 + GSM/GPRS + GPS"] -->|"sensor readings"| B["ThingSpeak"]
    B --> C["Cardio Care app"]
    C <-->|"this API"| D["Express on Heroku"]
    D <--> E[("MongoDB Atlas")]
```

## Tech stack

Node.js, Express, Mongoose, MongoDB Atlas, deployed on Heroku.

## API

All endpoints take and return JSON.

| Endpoint | What it does |
|---|---|
| `POST /api/login` | Starts sign-in for a mobile number: creates the user if new and generates a one-time passcode |
| `POST /api/checkLogin` | Checks the passcode and returns the user |
| `POST /api/updateUserInfo` | Saves name and date of birth during sign-up, plus a first emergency contact |
| `POST /api/getUser` | Returns a user's profile |
| `POST /api/updateUser` | Updates name, date of birth, mobile number and avatar |
| `POST /api/addEmergencyContact` | Adds an emergency contact |
| `POST /api/getEmergencyContacts` | Lists a user's emergency contacts |

Each user record holds a mobile number, name, date of birth, avatar, an optional device ID linking them to their ECG device, and a list of emergency contacts.

## Running it locally

You'll need Node.js and a MongoDB database (a free MongoDB Atlas cluster works).

```bash
npm install
export MONGO_URI="your MongoDB connection string"
node server.js       # listens on PORT, or 8080 by default
```

## What I'd do differently now

This was a student prototype. With a few years of running production SaaS behind me, these are the first changes I'd make:

- **Authentication.** Endpoints currently trust the user ID sent by the app. I'd issue signed tokens after OTP verification and check them on every request.
- **Safer OTPs.** Passcodes should expire, be stored hashed, be rate-limited, and go out through an SMS provider.
- **Validation and errors.** Validate request bodies and return consistent error responses.
- **Configuration.** Keep all secrets in environment variables or a secrets manager.
- **Sensor data in our own platform.** Rather than relying on ThingSpeak, I'd take readings in over MQTT and store them in a time-series database alongside the user data.
