FREIGHT STACK — GitHub Pages upload files

Upload these items to the ROOT of your GitHub repository:
- index.html
- manifest.webmanifest
- sw.js
- icons/ (folder containing icon-192.png and icon-512.png)

Then go to repository Settings > Pages:
- Source: Deploy from a branch
- Branch: main
- Folder: /(root)
- Save

After publishing, open the GitHub Pages URL in Chrome on Android and choose
Install app / Add to Home screen. On iPhone, open in Safari and choose
Share > Add to Home Screen.

Note: This creates an installable web app (PWA), not a compiled Android APK.
