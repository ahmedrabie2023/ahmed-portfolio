# Flutter apps

Mobile apps built with Flutter and Dart. Each app has its own repository, so this folder is the index: it links to each one and says what it does.

| App | Repository | What it does | Stack |
| --- | --- | --- | --- |
| Supermarket delivery app | [supermarket_app](https://github.com/ahmedrabie2023/supermarket_app) | Customer app and admin panel for a supermarket delivery service: sign-in, categorised products, search and filtering, cash and card checkout, order history, and an admin side to manage orders, payment options and statuses (new, in progress, delivered, cancelled) | Flutter, Firebase Auth, Provider, image_picker, url_launcher, google_fonts |
| Quran memorisation | [quran_memorization](https://github.com/ahmedrabie2023/quran_memorization) | Manages a Quran memorisation programme: students, what they have memorised, and their progress over time | Flutter, flutter_bloc, google_fonts |
| AI-Lingo | [ai_lingo](https://github.com/ahmedrabie2023/ai_lingo) | English learning app with interactive conversations, personalised feedback and conversation history | Flutter, Firebase Auth, flutter_bloc |
| BMI calculator | [Bmi_calculator](https://github.com/ahmedrabie2023/Bmi_calculator) | Body mass index calculator that turns a height and weight into a BMI reading and a status, with dialog feedback | Flutter, flutter_bloc, awesome_dialog, flutter_icon_launcher |

## Notes

- The supermarket app is the largest of the four. It was built as freelance work for a client and is the one to open first.
- Each repository has its own README with setup steps and screenshots.
- State management is Bloc in three of the four apps, and Provider in the supermarket app alongside Firebase.

## Running any of them

```bash
git clone https://github.com/ahmedrabie2023/<repo>.git
cd <repo>
flutter pub get
flutter run
```

The Firebase apps (supermarket app and AI-Lingo) need their own Firebase project and a `google-services.json` in `android/app/` before they will sign in.
