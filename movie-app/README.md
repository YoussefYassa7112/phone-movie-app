# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Setting up NativeWind

This project uses [NativeWind](https://www.nativewind.dev/) for styling with Tailwind CSS.

### Installation

1. Install NativeWind and Tailwind CSS dependencies:

   ```bash
   npm install nativewind
   npm install --save-dev tailwindcss prettier-plugin-tailwindcss
   ```

2. Initialize Tailwind CSS:

   ```bash
   npx tailwindcss init
   ```

### Configuration

1. **Update `tailwind.config.js`:**

   ```js
   /** @type {import('tailwindcss').Config} */
   module.exports = {
     content: [
       "./app/**/*.{js,jsx,ts,tsx}",
       "./components/**/*.{js,jsx,ts,tsx}",
     ],
     presets: [require("nativewind/preset")],
     theme: {
       extend: {},
     },
     plugins: [],
   };
   ```

2. **Create `global.css` in the root directory:**

   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```

3. **Create/update `babel.config.js`:**

   ```js
   module.exports = function (api) {
     api.cache(true);
     return {
       presets: [
         ["babel-preset-expo", { jsxImportSource: "nativewind" }],
         "nativewind/babel",
       ],
     };
   };
   ```

4. **Create `metro.config.js`:**

   ```js
   const { getDefaultConfig } = require("expo/metro-config");
   const { withNativeWind } = require("nativewind/metro");

   const config = getDefaultConfig(__dirname);

   module.exports = withNativeWind(config, {
     input: "./global.css",
   });
   ```

5. **Import global styles in your root layout (`app/_layout.tsx`):**

   ```tsx
   import "../global.css";
   ```

6. **Update `app.json` to use Metro bundler:**

   ```json
   {
     "expo": {
       "web": {
         "bundler": "metro"
       }
     }
   }
   ```

7. **Create `nativewind-env.d.ts` for TypeScript support:**

   ```ts
   /// <reference types="nativewind/types" />
   ```

8. **Start the development server:**

   ```bash
   npx expo start -c
   ```

   The `-c` flag clears the cache to ensure all configurations are applied.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.
- [NativeWind documentation](https://www.nativewind.dev/): Learn how to style your app with Tailwind CSS.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.