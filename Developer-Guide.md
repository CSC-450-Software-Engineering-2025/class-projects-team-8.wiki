## Developer Tools - Install / Download Links
### Node.js (includes npm)
* Required for both front end and backend
* Download LTS version from the official site: https://nodejs.org/

### Ionic CLI
* Command line tool for creating, building, managing ionic apps
* Official Ionic “How to Install CLI” page: https://ionicframework.com/docs/intro/cli

### Express.js
* Install via npm in your Node project (part of Node.js)
* Official Express installation docs: https://expressjs.com/en/starter/installing.html

### Python 3
* For AI components + Fast API  
* Official Python download page: https://www.python.org/downloads/

### Fast API + ASGI server
* Install via pip in python environment
* VS Code FastAPI tutorial: https://code.visualstudio.com/docs/python/tutorial-fastapi

### Mobile SDKs / Emulators
* Android Studio (for Android builds), Xcode (for iOS, macOS): https://developer.android.com/studio
* See Ionic docs for "native build": https://ionicstart.com/modules/setting-up-environment/

***
## Tutorials
### Ionic
* How to Install and Develop Your First Ionic App – Step-by-Step Guide (MoldStud)
* https://moldstud.com/articles/p-how-to-install-and-develop-your-first-ionic-app-step-by-step-guide
### Node.js
* How to Get Started with Node.js and Express (DigitalOcean)
* https://www.digitalocean.com/community/tutorials/nodejs-express-basics
### Express
* Setup Node.js Express Project: A Beginner’s Guide (daily.dev)
* https://daily.dev/blog/setup-nodejs-express-project-a-beginners-guide
### FastAPI
* First Steps — FastAPI Tutorial (official docs) - https://fastapi.tiangolo.com/tutorial/first-steps/
* Getting Started with Python and FastAPI: A Complete Beginner’s Guide (PyImageSearch) - https://pyimagesearch.com/2025/03/17/getting-started-with-python-and-fastapi-a-complete-beginners-guide/
* Real Python: FastAPI-Python Web APIs - https://realpython.com/fastapi-python-web-apis/

***
# 🧩 Android Studio Installation Guide
## Step 1: Download Android Studio
Go to the official site: [https://developer.android.com/studio](https://developer.android.com/studio)  
Click **“Download Android Studio”**, then install it like any normal app.
## Step 2: Install Required Components During Setup
When Android Studio first launches:  
- Leave all options checked (**Android SDK**, **SDK Platform**, **Virtual Device**, etc.).  
- It will automatically install **SDK tools** and the **emulator**.  
You can confirm later under: **File → Settings → Appearance & Behavior → System Settings → Android SDK**  
Make sure these are checked:  
- ✅ Android SDK Platform (latest version)  
- ✅ Android SDK Build-Tools  
- ✅ Android Emulator  
- ✅ Android SDK Command-line Tools  
## Step 3: Set Environment Variables (for CLI use)
After installation, you’ll want the command-line tools to work (so `ionic cap open android` and builds work properly).
### 🪟 On Windows
1. Press **Start →** search “Environment Variables” → select **Edit the system environment variables**  
2. Click **Environment Variables...**  
3. Under **System variables**, select `Path` → **Edit**  
4. Add the path to your SDK tools. It’s usually something like:  
   `C:\Users\<YourName>\AppData\Local\Android\Sdk\platform-tools`  
5. Click **OK** on all dialogs.
### 🍎 On macOS
Add this to your `~/.zshrc` or `~/.bash_profile`:  
```bash
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
```
Then run:  
```bash
source ~/.zshrc
```
## Step 4: Create an Android Emulator (AVD)
1. Open **Android Studio**.  
2. Go to **Device Manager → Create Device**.  
3. Pick a device (e.g., **Pixel 7**).  
4. Choose a **system image** (Android 14 or latest).  
5. Click **Finish**.  
You can now start it any time from the **Device Manager**.
## Step 5: Open Your Ionic Project in Android Studio
From your Ionic project folder:  
```bash
ionic build
ionic cap sync
```
1. Launch android studio and open the android file in the munch-match directory.
2. In Android Studio: File → Settings → Build, Execution, Deployment → Build Tools → Gradle
3. Make sure Gradle JDK is explicitly set to Embedded JDK 17.
4. Do not leave it on “Use JAVA_HOME” unless your JAVA_HOME is pointing to JDK 17.
5. Ensure configuration is set to app. 
6. Click **Run ▶️** (top toolbar) and select your emulator — your Ionic app will launch like a real Android app.
7. Note; after any changes have been made to the project ensure to run 
'''bash
ionic build
ionic cap sync
'''
## Step 6: Run on a Real Phone
1. On your phone → enable **Developer Options → USB Debugging**.  
2. Connect via USB.
3. If the phone is a Samsung; ensure to install the USB driver: https://developer.samsung.com/mobile/android-usb-driver.html
4. Enter the following command into your terminal to ensure your device is connected properly:
```bash
adb devices
```
5. Then run:
```bash
ionic cap run android -1 --external
```
6. You should see your connected device on the list. Select it with the arrow keys and press enter.
7. The app should be installed on your real device.
8. If the app is insatlled properly but only shows a white screen on the real phone but works properly on the emulator. Update the phone and ensure chrome web viewis up to date. With the phone still plugged in run the following command to check;
```bash
adb shell dumpsys webviewupdate
```
9. Look for this line:
```bash
Current WebView package (name, version): (com.android.chrome, 66.0.3359.126)
```
10. Anything below 80.0.0000.000 will not work. Go to google play store and manually update chrome if it does not do so automatically.



# Linting Guide

This project uses **ESLint** to check code quality and maintain consistent formatting across all TypeScript and React files.

## 🔍 Check for Issues

Run the following command to scan your code:

```bash
npx eslint "src/**/*.{ts,tsx,js,jsx}"
