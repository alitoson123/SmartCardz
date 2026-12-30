# Cardify

An AI flashcard app for learning vocabulary, with spaced repetition. Live on Google Play and the App Store.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black) ![Bloc](https://img.shields.io/badge/State-Bloc%2FCubit-5A45FF) ![RevenueCat](https://img.shields.io/badge/RevenueCat-F2545B?logo=revenuecat&logoColor=white)

**[Google Play](https://play.google.com/store/apps/details?id=com.cardify.smartcards)** · **[App Store](https://apps.apple.com/us/app/cardify-ai-flashcards/id6768819763)**

Type a word or phrase in one language and Cardify builds the card for you in another: definition, word type, example and image. It then decides when you should see each card again, based on how well you remembered it.

## Features

- **AI card generation:** enter one or several words, choose the input and output languages, and preview the cards before saving
- **Manual cards:** front/back or front-only cards, with images from the camera or gallery
- **Spaced repetition:** rate each card Again, Medium or Easy, and the scheduler sets the next review
- **Organization:** collections and folders, search, and counts of due cards
- **Review tools:** a drawing whiteboard during revision
- **Study reminders:** custom daily notifications
- **Accounts:** email, Google and Apple sign-in, with data synced through Firestore
- **Cardify Pro:** subscriptions through RevenueCat, plus promo codes
- **Personalization:** English and Arabic interface, light and dark themes

## How the scheduler works

The logic is in [`SM2_algorithm.dart`](lib/Features/Revision/Presentation/View_model/logic/SM2_algorithm.dart). It extends SM-2 with the card states used by apps like Anki:

| State | What happens |
|---|---|
| New | "Easy" skips straight to review in 4 days; other ratings start the learning steps |
| Learning | Short steps of 1 and 10 minutes until the card graduates |
| Review | Intervals grow using the card's ease factor |
| Relearning | A forgotten card repeats a 10-minute step before returning to review |

AI usage has separate free and Pro quotas, updated inside Firestore transactions so parallel requests cannot exceed the limit.

## Tech stack

| Area | Tools |
|---|---|
| App | Flutter, Dart, Bloc/Cubit, get_it, go_router |
| Backend | Firebase Auth, Firestore, Storage, Remote Config, Cloud Functions (TypeScript) |
| AI | Separate generation API: [smartcardz-ai](https://github.com/Abdullah-MLE/smartcardz-ai) |
| Local storage | Hive, SharedPreferences |
| Payments | RevenueCat |
| Networking | Dio |

## Project structure

```text
lib/
├── core/          services, routing, themes, errors, shared cubits and widgets
├── Features/      Auth, Home, Add_normal_card, Add_and_show_card_with_AI, Revision, Settings...
│   └── <feature>/ Data · Domain · Presentation
└── l10n/          English and Arabic strings
functions/         Cloud Functions that delete unused card images
```

## Getting started

You need the Flutter SDK (Dart 3.9.2 or newer) and an Android or iOS device or emulator.

```bash
git clone https://github.com/alitoson123/SmartCardz.git
cd SmartCardz
flutter pub get
flutter run
```

To use your own backend, create a Firebase project and run `flutterfire configure`. Subscriptions also need your own RevenueCat keys.

## Author

**Ali Toson**, Flutter developer · [Portfolio](https://ali-toson.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ali-toson/) · [GitHub](https://github.com/alitoson123)
