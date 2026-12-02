# AuthFormValidation

> Sign-up and sign-in forms with client-side validation - strong passwords, email and phone checks - built with Flutter.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

Sign-up and sign-in forms with strict client-side validation: a welcome screen, a registration form (name, email, phone, password, confirm password) and a sign-in form (email, password), each field checked before submit with error messages.

## Features

- Welcome screen with sign-in and register buttons
- Sign-up form: full name, email, phone, password and confirm password
- Sign-in form: email and password
- Password show/hide toggle on both forms
- Validation with error messages in a SnackBar
- Success dialogs on valid submit

## Validation rules

| Field | Rule |
|---|---|
| Full name | Must not be empty |
| Email | Must contain `@` and `.` |
| Phone | 11-12 digits |
| Password | 8+ characters with uppercase, lowercase, digit and a special character |
| Confirm password | Must match the password |

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Dependencies | `cupertino_icons` 0.1.3 (only one) |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/AuthFormValidation.git
cd AuthFormValidation
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart         # Entry point, amber theme, home: WelcomePage
  WelcomePage.dart  # Welcome screen (SOFCO LLC) with sign-in / register buttons
  Signup.dart       # Registration form + manual validation
  Signin.dart       # Sign-in form + manual validation
assets/             # 4 tutorial screenshots (unused, not declared in pubspec.yaml)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
