JOROM BOOKS — FIREBASE READER ACCOUNT UPDATE
============================================

WHAT THIS UPDATE DOES
- Uses your latest supplied book cover.
- Adds real Firebase email/password account creation, sign-in and sign-out.
- Keeps the reader signed in on the same browser/device using Firebase local persistence.
- Checks a Firestore entitlement record before showing pages 11–132.
- Does NOT collect payments yet. The KSh 100 payment button remains disabled until a secure payment backend and merchant gateway are connected.

FILES TO UPLOAD
- index.html
- firebase-config.js
- firestore.rules (upload these rules in Firebase Console; do not put this file in the website)
- cover.jpg
- previews/ folder and all 10 page preview JPGs

STEP 1 — CREATE FIREBASE PROJECT
1. Open https://console.firebase.google.com/ and sign in with your Google account.
2. Select Add project and create a project, e.g. jorom-books.
3. In Project Overview, select the Web icon (</>) to register a web app.
4. Give it a name such as Jorom Books. Register the app.
5. Firebase displays a configuration object. Copy the values into firebase-config.js, replacing every PASTE_ and YOUR_ placeholder. Do not paste a service-account private key here.

STEP 2 — TURN ON EMAIL/PASSWORD SIGN-IN
1. In Firebase Console, open Build > Authentication.
2. Select Get started, then Sign-in method.
3. Enable Email/Password and save.
4. In Authentication > Settings > Authorized domains, add the exact website hostname where the GitHub Pages site is published (for example, yourname.github.io or your custom domain). Do not include https:// or a page path.

STEP 3 — CREATE FIRESTORE DATABASE AND APPLY RULES
1. Open Build > Firestore Database and create the database.
2. Open the Rules tab.
3. Replace the rules with the contents of firestore.rules in this package and Publish.
4. These rules let a signed-in reader read only their own paid-access record. They deliberately prevent the website from granting paid access to itself.

STEP 4 — UPLOAD TO GITHUB
1. Open your repository on GitHub and choose Add file > Upload files.
2. Upload index.html, firebase-config.js and cover.jpg to the repository root, replacing the old versions.
3. Upload the previews folder and its 10 JPG files, keeping the folder name previews.
4. Commit changes to the main branch.
5. In Settings > Pages, ensure Deploy from a branch, main, /(root) is selected. Wait for deployment, then open the published website and test Create account and Sign in.

IMPORTANT ABOUT THE KSh 100 PAYMENT
GitHub Pages is static hosting. Firebase Authentication makes accounts work, but it does not securely receive or verify Mastercard/M-Pesa/Airtel Money payments. The payment button is intentionally disabled. A trusted server (for example Firebase Cloud Functions or another backend) must create the gateway checkout and verify the payment callback before setting users/{uid}.paid=true using server-side Admin SDK credentials. Never put gateway secret keys or Firebase service-account keys in index.html or firebase-config.js. Never share card number, PIN, CVV, OTP or passwords in chat.

TROUBLESHOOTING
- If Create account says Firebase is not configured, check firebase-config.js and make sure no placeholders remain.
- If Firebase says unauthorized domain, add the exact published hostname under Authentication > Settings > Authorized domains.
- If an email is already registered, use Sign in.
- If the site still shows the old version, refresh after GitHub Pages finishes deploying; try a private/incognito tab if necessary.

Firebase documentation: https://firebase.google.com/docs/auth/web/password-auth
GitHub Pages documentation: https://docs.github.com/pages
