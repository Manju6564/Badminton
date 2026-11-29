# Badminton Booking Rota

Tracks who books the 1-hour Playo slot each day. Members: Manjunath, Vineeth, Sharan, Yashwanth, Ajay. There is no booking limit. The site counts how many times each person has booked, and "Next to book" points to whoever has booked the fewest times. A guest who pays on a day can be marked with "Someone else" and is not counted for any member.

## Files
- `index.html` : the whole website
- `README.md` : this guide

## 1. Upload to GitHub
1. Sign in at github.com and click **New repository**.
2. Name it `badminton-booking`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` and `README.md`, then click **Commit changes**.

## 2. Turn on GitHub Pages
1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, set Source to **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then click **Save**.
4. Wait about a minute. Your site is at `https://<your-username>.github.io/badminton-booking/`.

## 3. Share data between all members (Firebase)
1. Go to console.firebase.google.com and click **Create a project** (turn off Analytics).
2. Open **Build → Realtime Database → Create Database** and pick any location.
3. Choose **Start in test mode** and click Enable.
4. Copy the database URL (looks like `https://xxxx-default-rtdb.firebaseio.com`).
5. In GitHub, open `index.html`, click the pencil icon, and find `const DB_URL_RAW = "";`.
6. Paste the URL between the quotes (no slash at the end), then click **Commit changes**.
7. Wait a minute, then refresh the site. The status should say "Live: shared with all members".

Test mode expires after 30 days. When it does, open Realtime Database → **Rules** in Firebase and extend or re-publish the rules.

## Delete PIN
Anyone can add a booking. Deleting needs a 4-digit PIN. Set yours in `index.html` at `const DELETE_PIN = "1234";` (change it before sharing the link).

## Daily use
1. Open the site and tap your name at the top.
2. Tap the day you booked on Playo, then press **I booked this on Playo**.
3. If a guest paid, tap **Someone else**, pick the day, and enter the guest's name.
4. Check **Times booked** to see the counts. The person with the lowest count books next.
