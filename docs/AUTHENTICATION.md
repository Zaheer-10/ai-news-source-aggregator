# Authentication: How Login Works

Authentication is the process of verifying who a user is (Logging in) and keeping them securely connected. Here is a simple explanation of how we built it for this project.

## No Magic Libraries
Often, developers use large third-party systems like Google Login or Auth0. For this app, to show you how things really work under the hood, **we built our own custom login system from scratch** using Python's FastAPI and basic security tools.

## The Signup Process
1. **User Details:** You enter your email, username, and password.
2. **Validation:** The code checks if the email looks real (`@` symbol) and if the password is strong enough.
3. **Hashing:** We **never** save your actual password! If your password is `apple123`, our app uses a mathematical blender (called `PBKDF2_SHA256`) to turn it into a messy, unreadable string of characters (a "hash"). We save that messy string in the database.
4. **Session Creation:** Once saved, you are successfully signed up!

## The Login Process
1. **Checking:** You type your email and password.
2. **Matching:** The app finds your email in the database.
3. **Password Check:** It puts your typed password through that same mathematical blender. If the new messy string perfectly matches the messy string stored in the database, the app knows you typed the correct password!

## Keeping You Logged In (Cookies & Sessions)
If the app didn't have "Sessions", you would have to type your password every time you clicked a new link. 

1. **The Token:** When you log in successfully, the backend generates a super long, random, and unique secret code (a Session Token).
2. **The Database:** It saves a copy of this token in the `user_sessions` table, linking it to your account.
3. **The Cookie:** It sends the token to your web browser and tells it to store it inside a "Cookie".
4. **Subsequent Visits:** Now, every time your browser asks the backend for data (like clicking "View Articles"), it secretly attaches that Cookie. The backend sees the cookie, checks the database, and says, *"Ah! I recognize this token. This is John! Let him in."*

## Logging Out
When you click **Logout**, the backend does two simple things:
1. It deletes the secret token from the database.
2. It tells your browser to delete the Cookie.
Now, the connection is broken, and you must log in again to get a new token.
