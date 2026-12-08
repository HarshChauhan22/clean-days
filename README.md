# Clean Days – Smoke & Sugar Tracker

A small calendar app for quitting smoking and sugar. Tap a day to cross it off:

- blue ╲ = no smoking that day
- pink ╱ = no sugar that day
- full ✕ = both clean

The top of the screen shows this month's progress. Below the calendar are your streaks and a month-by-month history.

It installs on Android as an app, with its own home-screen icon. It opens full screen and works with no internet.

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app (layout, styles and code) |
| `manifest.webmanifest` | Tells Android the app's name, icon and colours so it can be installed |
| `sw.js` | Service worker: saves the app on the phone so it opens offline |
| `icons/` | App icons (192, 512, a "maskable" one for Android's round icons, and one for iPhone) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Put it on GitHub Pages

1. Sign in at github.com and create a **new repository**, for example `clean-days`. Make it **Public**. On a free account, GitHub Pages only works for public repositories.
2. Upload every file and the `icons` folder to the **top level** of the repository:
   - On a computer: **Add file → Upload files**, drag everything in, then **Commit changes**.
   - Or with git:
     ```bash
     git init
     git add .
     git commit -m "Clean Days app"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/clean-days.git
     git push -u origin main
     ```
3. In the repository, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch **main** and folder **/ (root)**, then **Save**.
4. Wait a minute or two. The address appears at the top of that page:
   `https://YOUR-USERNAME.github.io/clean-days/`

## Install it on your Android phone

1. Open that address in **Chrome**.
2. Tap **⋮ → Install app**. On some phones it's **Add to Home screen → Install**.
3. The Clean Days icon appears on your home screen and in your app drawer. It opens full screen, like any other app.

## Your data

- Your crosses are saved **only on your phone**, inside the installed app. Nothing is sent anywhere.
- Use **Save backup** at the bottom of the app now and then. It saves a `.json` file to your Downloads folder.
- If you uninstall the app, clear Chrome's data or change phones, install it again and tap **Restore backup**.

## Changing the app later

1. Edit `index.html` and commit the change.
2. Open `sw.js` and change `VERSION` (for example `clean-days-v1` → `clean-days-v2`), then commit that too.
3. The phone picks up the new version the next time you open the app with internet. Sometimes it takes a second open.

Your saved days are kept when the app updates.
