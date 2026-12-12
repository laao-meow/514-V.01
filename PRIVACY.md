# Privacy Policy

_Last updated: 12/12/2026_

This policy explains what 514 does with your information. 514 is a free desktop app made by Conor McEnery ("we", "us"). Contact: [514support@gmail.com](mailto:514support@gmail.com).

## The short version

- Everything 514 saves stays **on your computer**. We do not run a server, and we never receive your data.
- When you use the tutor, marking or paper making, what you send goes **directly from your computer to the AI provider you chose** (Anthropic, OpenAI or Google).
- There are **no ads, no analytics, no tracking and no cookies**, and we never sell or share your data.
- You can delete everything at any time in **Settings → Your data**.

## What 514 keeps on your computer

| What | Where |
|---|---|
| Settings, including any API keys you paste in | the app's data folder (on Windows: `%APPDATA%\514\data`) |
| Tutor sessions, papers, marks, photos of your work, your Neural Network, question bank, flashcards, mistakes and study-timer history | the app's data folder |
| Calendar events, and the sign-in for Google Calendar if you link it | the app's data folder |
| Health information you choose to add: workouts, runs and rides, food, weight, climbing sessions, books you have read from Goodreads, and the keys for Hevy or Strava or your Goodreads profile link if you link them | the app's data folder |
| Anything you save on the Other page | the app's data folder |
| Your module folders (lecture notes, past papers and so on) | `Documents\514\Tutor` |
| Small preferences (for example the last module you picked, or a running timer) | the app window's local storage |
| Transcripts of tutor sessions, when you use your Claude sign-in | Claude Code's own folder on your computer (`.claude`) |
| A start-up log with technical errors only | the app's folder (`server.log`) |

Health information is sensitive. 514 keeps it on your computer. It only goes to your AI provider when you press **Compare with AI** on the Health tab, and then only your Hevy workouts, food and weight from the last 12 weeks. Strava data is never sent to an AI provider.

API keys and sign-ins are saved in a plain file in the data folder. Anyone who can use your computer account can read them, so keep your account protected.

## What leaves your computer, and why

514 only contacts these services, and only when you use the feature listed:

| Service | When | What is sent |
|---|---|---|
| **Anthropic (Claude)** | You use the tutor, marking, paper making or the Neural Network with Claude | Your messages, photos, notes and files from your module folders that the tutor needs. With your Claude sign-in, usage telemetry and error reporting are switched off. |
| **Your AI provider (health comparison)** | Only when you press Compare with AI on the Health tab | Your Hevy workouts, daily food totals and weights from the last 12 weeks. Never Strava data. |
| **OpenAI (ChatGPT)** or **Google (Gemini)** | Only if you add their key and choose their models | The same kind of content as above |
| **Web search** (through Claude) | Only when "Background research" is on in Settings | Search queries the tutor writes to check facts |
| **Google Calendar** | Only if you link Google in Calendar | Your calendar events, read and written in both directions so both stay in step |
| **Goodreads** | Only if you add your Goodreads profile link to a "Finished a book" habit | A request for the public list of your "Read" shelf, about once an hour while the app is open. Nothing else is sent. |
| **Hevy** | Only if you add your Hevy key in Health | Your key, to download your own workouts |
| **Strava** | Only if you link Strava in Health | Your sign-in, to download your own activities |
| **Supabase** | Only if you run the one-time import from the old question-bank app | Your sync email and password, to sign in and download your own questions. The password is not saved. |
| **GitHub** | When the app checks for or downloads an update | A normal web request (GitHub sees your IP address). No personal data. |

Each provider handles what you send under its own privacy policy and terms. Please read them, especially for the AI provider you use:
[Anthropic](https://www.anthropic.com/legal/privacy), [OpenAI](https://openai.com/policies/privacy-policy), [Google](https://policies.google.com/privacy), [Supabase](https://supabase.com/privacy), [Goodreads](https://www.goodreads.com/about/privacy), [Hevy](https://www.hevyapp.com/legal/privacy-policy/), [Strava](https://www.strava.com/legal/privacy), [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## Google user data

If you link Google Calendar, 514 asks Google for access to your calendars so it can show your events and keep them in step with the app's calendar. This includes adding the next spaced-repetition review to a module's event. 514 uses this access only for those calendar features, on your own computer. It never sends your Google data to us or to anyone else, never uses it for ads, and never lets people read it. It is never sent to an AI provider either. 514's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. You can remove access at any time with Disconnect in Calendar, with Delete all my data, or from your [Google Account permissions](https://myaccount.google.com/permissions).

## What we do not do

- We do not collect, store, sell, rent or share your personal information.
- We do not use cookies, advertising IDs, analytics or tracking.
- We do not send you emails or marketing.

## Age

514 is only for people aged **18 or over**. Do not use it if you are younger. We do not knowingly process information about children.

## Your choices and rights

Because your data never reaches us, you control it directly:

- **See it:** Help → Open data folder shows every file the app saved. The files are plain JSON you can open.
- **Correct it:** edit or delete items inside the app.
- **Delete it:** Settings → Your data → Delete all my data. This also cancels 514's access to Google Calendar. You can also uninstall the app and delete the folders listed above.
- **Data held by an AI provider:** ask that provider directly, using the links above.

If you have a question or a request, email [514support@gmail.com](mailto:514support@gmail.com).

## Security

Your data is stored in normal files under your computer account. The app's built-in server only listens on your own computer (127.0.0.1), so other devices cannot reach it.

## Changes

If this policy changes, the new version will appear in the app with a new date, and you will be asked to agree again before carrying on.
