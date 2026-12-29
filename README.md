# Badminton Booking Rota

Tracks who books the Playo slot each day (1 hour by default, extra hours can be added). Members: Manjunath, Vineeth, Sharan, Yashwanth, Ajay. The site counts how many times each person has booked, and "Next to book" points to whoever has booked the fewest times. A guest who pays can be marked with "Someone else" and is not counted for any member.

## Files
- `index.html` : the whole website (name must be exactly this, lowercase)
- `README.md` : this guide

## Settings (top of the script in index.html)
- `const DB_URL = "..."` : your Firebase Realtime Database URL
- `const WEEKDAY_RATE = 350;` and `const WEEKEND_RATE = 400;` : price per hour (Mon–Fri / Sat–Sun)
- `const PIN = "1234";` : 4-digit PIN needed to add, delete or edit names. Change it before sharing the link.
- `const MAX_HOURS_PER_DAY = 4;` : how many hours can be booked on one day

## Upload to GitHub
1. Create a new Public repository and upload `index.html` and `README.md` (**Add file → Upload files**), then click Commit changes.
2. Open **Settings → Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, and Save.
3. Wait a minute or two. The site is at `https://<your-username>.github.io/<repo-name>/`.

## Firebase (shared data)
1. At console.firebase.google.com create a project, then **Build → Realtime Database → Create Database → test mode**.
2. Copy the database URL (like `https://xxxx-default-rtdb.firebaseio.com`) into `const DB_URL`.
3. Under **Rules**, use `{ "rules": { ".read": true, ".write": true } }` and click Publish.
4. Refresh the site. The status should say "Live: shared with all members".

## Daily use
1. Open the site and tap your name at the top.
2. Tap the day you booked on Playo and press **I booked this on Playo**. Enter the PIN.
3. If you book one more hour the same day, press **Add extra hour** on that day.
4. If a guest paid, tap **Someone else**, pick the day, enter the PIN and the guest's name.
5. To remove a booking, press **Delete** next to it and enter the PIN.
6. At the end of the month, open that month on the calendar and read the **Settlement** panel. It shows what each person paid, their equal share, and who pays whom. Guest hours are not split.
7. **Times booked**, the counts on the name chips and **Next to book** follow the month shown on the calendar, so they start fresh each month. The person with the lowest count that month books next.
