NINJA TREATS ADMIN — GITHUB ROOT UPLOAD

Upload these six files directly into the ROOT of your GitHub Pages repository:
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png
- README.txt (optional)

No icons/ folder is needed. The manifest and service worker already point to the root-level icon files.

IMPORTANT:
1. Keep the filenames exactly as shown.
2. Replace the existing index.html if it is the admin app's current file.
3. Commit the files.
4. Wait for GitHub Pages to deploy.
5. Open the GitHub Pages HTTPS URL in Chrome on Android.
6. Chrome menu > Install app / Add to Home screen.

If your repository is a customer-facing menu website, do not overwrite its index.html. Instead, put this admin app in a separate repository or in a subfolder created through GitHub's web editor, and adjust the deployment path accordingly.
