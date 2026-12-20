# NyayaSetu — Secure Android E-Voting App

NyayaSetu is a Kotlin-based Android e-voting application that verifies voters with an email OTP, confirms the vote with device biometrics, and records votes in Firebase Firestore using a transaction so a voter can vote only once.

The Android project lives in `EVotingApp/EVotingApp/`.

## Features

- Voter validation against Firestore using Voter ID and registered email
- One-time email OTP delivery through the SendGrid API (Retrofit)
- OTP verification before entering the voting screen
- Biometric confirmation before a vote is cast
- Constituency-based candidate list displayed with `RecyclerView` and candidate logos
- Firestore transaction that increments the candidate's vote count, marks the voter as voted, and writes an audit record in `Votes`
- Duplicate-vote checks at both login and voting time
- Vote success confirmation screen

## Tech Stack

- Language: Kotlin
- IDE / Build: Android Studio, Gradle (Kotlin DSL)
- SDK: compile/target SDK 34, min SDK 21, JDK 17
- Backend: Firebase Firestore, Firebase Analytics
- Networking: Retrofit 2, OkHttp, Gson
- Email: SendGrid v3 API
- UI: XML layouts, Material Components, RecyclerView, Jetpack Compose theme
- Authentication: Email OTP, AndroidX Biometric
- Image loading: Glide / Picasso

## Project Structure

```
Nyayasetu/
├── NyayaSetu_ReadMe.md
├── candidates_imgs/                  # Candidate photos used for the app
└── EVotingApp/EVotingApp/
    ├── app/
    │   ├── build.gradle.kts
    │   └── src/main/
    │       ├── AndroidManifest.xml
    │       ├── java/com/example/evotingapp/
    │       │   ├── MainActivity.kt                 # Voter ID + email validation, send OTP
    │       │   ├── OtpVerificationActivity.kt      # OTP check
    │       │   ├── VotingActivity.kt               # Candidates, biometrics, vote transaction
    │       │   ├── VoteSuccessActivity.kt
    │       │   ├── Candidate.kt
    │       │   ├── CandidateAdapter.kt
    │       │   ├── CandidateListAdapter.kt
    │       │   ├── RetrofitClientInstance.kt
    │       │   ├── SendGridAPIService.kt
    │       │   ├── SendGridEmailData.kt
    │       │   └── ui/theme/
    │       └── res/                                # Layouts, drawables, raw success animation
    ├── build.gradle.kts
    ├── gradle.properties
    └── settings.gradle.kts
```

## App Workflow

1. User enters Voter ID and registered email.
2. App looks up `Voters/{voterId}` in Firestore and rejects missing, mismatched, or already-voted records.
3. A six-digit OTP is generated and emailed through SendGrid.
4. User enters the OTP; on success the app opens the voting screen with the Voter ID.
5. Candidates are fetched from `Candidates` where `constituency` matches the voter's constituency.
6. Selecting a candidate prompts biometric authentication.
7. A Firestore transaction records the vote, increments the candidate's `votes`, sets `Voters/{voterId}.hasvoted = true`, and writes a document to `Votes`.
8. The user sees the vote success screen.

## Firestore Collections

| Collection | Document / fields |
| --- | --- |
| `Voters` | Document ID = Voter ID; fields: `name`, `email`, `constituency`, `hasvoted` |
| `Candidates` | Document ID = candidate ID; fields: `name`, `party`, `logoUrl`, `constituency`, `votes` |
| `Votes` | Document ID = Voter ID; fields: `voterId`, `name`, `email`, `constituency`, `votedFor`, `timestamp` |

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Pranay277/Nyayasetu.git
   cd Nyayasetu
   ```

2. Open `EVotingApp/EVotingApp/` as the project root in Android Studio (Gradle sync requires internet access).

3. Add your Firebase Android config file at `EVotingApp/EVotingApp/app/google-services.json` and enable Firestore in the Firebase console. This file is intentionally gitignored.

4. Provide the SendGrid API key as a Gradle project property, either in `EVotingApp/EVotingApp/gradle.properties`:

   ```properties
   SENDGRID_API_KEY=your_sendgrid_api_key
   ```

   or on the command line with `-PSENDGRID_API_KEY=...`. The app reads it through `BuildConfig.SENDGRID_API_KEY` (an empty value is used if not provided).

5. Set the verified sender address in `sendOtpToEmail()` in `MainActivity.kt` if it is not already configured for your SendGrid account.

6. Connect a device/emulator with biometrics configured and click **Run**, or build from the command line:

   ```bash
   cd EVotingApp/EVotingApp
   ./gradlew assembleDebug
   ```

## Security Notes

- Keep `google-services.json` and the SendGrid API key out of version control; both are gitignored.
- Enforce the one-vote rule with Firestore security rules as well as client-side checks; client checks alone are not authoritative.
- OTP comparison currently happens on the device (`OtpVerificationActivity.kt`). For production, verify OTPs server-side and avoid logging the SendGrid `Authorization` header or email body (`RetrofitClientInstance.kt` uses `HttpLoggingInterceptor.Level.BODY`).

## License

This project is intended for educational and demonstration purposes.
