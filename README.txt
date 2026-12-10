OGZEN Android app project

Features:
- Manually add money and record spending
- Total balance, added total, and spent total
- Recent activity history
- Data saved locally on the phone using WebView local storage
- Works offline; no bank connection or account login

Build the APK:
1. Install Android Studio on a computer.
2. Open the OGZEN folder in Android Studio.
3. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the APK location (usually app/build/outputs/apk/debug/app-debug.apk).

Important:
- This project source is provided, not a precompiled APK. This environment does not have the Android SDK/Gradle build tools needed to compile an APK here.
- Your balance is manually entered and stored only on this device. It does not verify real cash or connect to a bank.
- Uninstalling or clearing app storage can erase the saved entries. Export/backup is not included in this first version.
