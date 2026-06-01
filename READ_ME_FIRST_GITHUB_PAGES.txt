MEMORA v14 - QR character result deploy package

This package is for GitHub Pages / Netlify static deployment.

What is fixed:
- The QR code link uses ?archive=...
- The archive data is embedded directly in the QR link.
- Phone scan does NOT depend on the computer's localStorage.
- The scanned page should open the full character/identity card, scores, path, and result details.
- Assets use relative paths for GitHub Pages project URLs like /repo-name/.

How to upload to GitHub:
1. Unzip this package.
2. Open the unzipped folder.
3. Upload the CONTENTS of this folder to the root of your GitHub repository.
4. The repository root must directly contain index.html, assets/, favicon.svg, icons.svg, and .nojekyll.
5. Do not upload the outer folder itself.
6. Settings > Pages: deploy from main branch, /root.
7. Wait for Actions / Pages deployment to finish.
8. Open https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/ and hard refresh.

How to test QR:
- Finish the website flow until the QR screen.
- The QR link shown under the code must contain ?archive=
- Scan it with your phone.
- It should open the Full Memory Archive / character identity card page.
