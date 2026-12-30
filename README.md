# Flutter Quiz App

A Flutter practice project that presents six questions about Flutter fundamentals, shuffles answer options, records selections and displays a score and answer summary.

## Getting started

Install Flutter with a Dart SDK compatible with the project's constraint (`>=3.3.3 <4.0.0`). Set up an emulator or connected device.

```sh
git clone https://github.com/AjiteshSinha17/quiz-app.git
cd quiz-app
flutter doctor
flutter pub get
flutter run
```

## Project structure

| Path | Responsibility |
| --- | --- |
| `lib/main.dart` | Application entry point |
| `lib/decor.dart` | Screen selection and collected answers |
| `lib/quizapp.dart` | Start screen |
| `lib/queston.dart` | Current question and answer selection |
| `lib/answer_button.dart` | Reusable answer button |
| `lib/data/questions.dart` | Local question bank |
| `lib/models/quiz.dart` | Question model |
| `lib/models/result_screen.dart` | Score and answer summary |

The quiz uses local data and widget state rather than a backend. Google Fonts provides typography; the quiz logo is declared as a bundled asset.

## Development checks

```sh
flutter analyze
flutter test
```

These are recommended local checks, not a claim that the current revision passes them. See the [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli).

## Known limitations

Restart now invokes the parent callback and clears the previous selections. The question index also stays in range when the final answer is submitted. These fixes still need verification on a Flutter emulator or physical device.

## Manual verification checklist

- Start a quiz and confirm that each selection advances to the next question.
- Complete all six questions and compare the displayed score with the answer summary.
- Tap Restart Quiz and verify that a second attempt starts with no retained answers.
- Check the question and summary layouts on a small screen.
