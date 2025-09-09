# Todo App with MongoDB

A React Native todo application with MongoDB database storage.

## Architecture

- **Frontend**: React Native app with TypeScript
- **Backend**: Express.js REST API  
- **Database**: MongoDB

## Prerequisites

- Node.js (v20+)
- MongoDB installed and running locally
- React Native development environment set up ([Guide](https://reactnative.dev/docs/set-up-your-environment))

## Setup Instructions

### 1. Start MongoDB
Make sure MongoDB is running locally on `mongodb://localhost:27017`

### 2. Start Backend Server
```bash
cd backend
npm start
```
The API server will run on `http://localhost:3000`

### 3. Start Metro & React Native App

First, start the Metro dev server:
```bash
npm start
```

Then in a new terminal, run the React Native app:

### Android

```sh
# Using npm
npm run android

# OR using Yarn
yarn android
```

### iOS

For iOS, remember to install CocoaPods dependencies (this only needs to be run on first clone or after updating native deps).

The first time you create a new project, run the Ruby bundler to install CocoaPods itself:

```sh
bundle install
```

Then, and every time you update your native dependencies, run:

```sh
bundle exec pod install
```

For more information, please visit [CocoaPods Getting Started guide](https://guides.cocoapods.org/using/getting-started.html).

```sh
# Using npm
npm run ios

# OR using Yarn
yarn ios
```

If everything is set up correctly, you should see your todo app running in the Android Emulator, iOS Simulator, or your connected device.

## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create new todo  
- `PUT /api/todos/:id` - Update todo
- `DELETE /api/todos/:id` - Delete todo
- `PATCH /api/todos/:id/toggle` - Toggle todo completion

## Features

- ✅ Add new todos
- ✅ Mark todos as complete/incomplete
- ✅ Edit todo titles (long press)
- ✅ Delete todos
- ✅ Progress tracking
- ✅ Persistent storage in MongoDB

## File Structure

```
├── App.tsx                     # Main React Native app
├── src/
│   ├── components/
│   │   ├── TodoList.tsx       # Main todo list component
│   │   └── TodoItem.tsx       # Individual todo item
│   ├── models/
│   │   └── Todo.ts            # Todo interface
│   └── services/
│       └── TodoService.ts     # API service methods
└── backend/
    ├── server.js              # Express server
    ├── models/
    │   └── Todo.js           # MongoDB schema
    └── .env                   # Environment variables
```

## Development Notes

Now that you have successfully run the app, let's make changes!

Open `App.tsx` in your text editor of choice and make some changes. When you save, your app will automatically update and reflect these changes — this is powered by [Fast Refresh](https://reactnative.dev/docs/fast-refresh).

When you want to forcefully reload, for example to reset the state of your app, you can perform a full reload:

- **Android**: Press the <kbd>R</kbd> key twice or select **"Reload"** from the **Dev Menu**, accessed via <kbd>Ctrl</kbd> + <kbd>M</kbd> (Windows/Linux) or <kbd>Cmd ⌘</kbd> + <kbd>M</kbd> (macOS).
- **iOS**: Press <kbd>R</kbd> in iOS Simulator.

## Congratulations! :tada:

You've successfully run and modified your React Native App. :partying_face:

### Now what?

- If you want to add this new React Native code to an existing application, check out the [Integration guide](https://reactnative.dev/docs/integration-with-existing-apps).
- If you're curious to learn more about React Native, check out the [docs](https://reactnative.dev/docs/getting-started).

# Troubleshooting

If you're having issues getting the above steps to work, see the [Troubleshooting](https://reactnative.dev/docs/troubleshooting) page.

# Learn More

To learn more about React Native, take a look at the following resources:

- [React Native Website](https://reactnative.dev) - learn more about React Native.
- [Getting Started](https://reactnative.dev/docs/environment-setup) - an **overview** of React Native and how setup your environment.
- [Learn the Basics](https://reactnative.dev/docs/getting-started) - a **guided tour** of the React Native **basics**.
- [Blog](https://reactnative.dev/blog) - read the latest official React Native **Blog** posts.
- [`@facebook/react-native`](https://github.com/facebook/react-native) - the Open Source; GitHub **repository** for React Native.
