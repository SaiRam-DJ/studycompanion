SMART STUDY COMPANION - install on your phone

Option A: free web hosting (easiest to install)
1. On github.com create a new public repository.
2. Upload all files from this folder (index.html must be at the top).
3. Repository Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Open the https://...github.io/... link on your phone.
5. Android Chrome: menu > Install app (or Add to Home screen).
   iPhone Safari: Share > Add to Home Screen.
After the first visit it also opens offline.

Option B: run it from your Android phone itself (no internet hosting)
1. Install Termux (from F-Droid), then run:  pkg install python
2. Run:  termux-setup-storage
3. Unzip this folder into Downloads, then:
   cd ~/storage/downloads/study-companion
   python -m http.server 8000 --bind 127.0.0.1
4. Open http://localhost:8000 in Chrome and choose Install app.

REMINDERS
In-app alerts work while the app is running. Phones pause closed or
background apps, so for reminders you can rely on, use the Calendar
buttons in the Study Planner.

UPDATING
Replace the files; the app loads the new version next time it is online.
Saved progress stays in the browser. Each web address keeps its own data,
so use Settings > Backup to move progress between them.
