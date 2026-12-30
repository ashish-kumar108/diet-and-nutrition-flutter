# Diet and Nutrition

A calorie tracker that works out a daily target from the user's details, then tracks meals against it.

## What it does

- Calculates the daily calorie target from age, height, weight, gender and activity level
- Splits the target into protein, carbs and fat
- Searches foods with the Nutritionix API
- Logs meals by category and suggests meals
- Shows progress with charts
- Keeps data on the device

## Run it

Get a free app ID and key from Nutritionix, then:

```bash
flutter pub get
flutter run \
  --dart-define=NUTRITIONIX_APP_ID=your_app_id \
  --dart-define=NUTRITIONIX_APP_KEY=your_app_key
```

The keys are passed at build time, so none are stored in this repository.

## Built with

Flutter, Dart, Nutritionix API, fl_chart, percent_indicator, flutter_bloc, shared_preferences

This is a learning project. Its numbers are estimates and not medical advice.


## About me

I'm Ashish Kumar, a Flutter developer. More work: [portfolio](https://ashish-kumar-flutter.vercel.app) | [GitHub profile](https://github.com/ashish-kumar108)
