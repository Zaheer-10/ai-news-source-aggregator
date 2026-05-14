# Database Details (Simplified)

Welcome! This guide explains how our application stores data in the database. Think of a database as a collection of spreadsheets (called **tables**) where we organize different types of information.

## How Many Tables Do We Have?
We have **6 tables** in total. Here is what each table does and the columns (data fields) it contains:

### 1. `users` Table
Stores the people who sign up for our app.
- **id**: A unique random text (UUID) for each user.
- **email**: The user's email address.
- **username**: A chosen screen name.
- **password_hash**: The encrypted version of their password (we never store plain text passwords!).
- **created_at / updated_at**: Timestamps to know when the account was made or changed.

### 2. `user_sessions` Table
Keeps you logged in so you don't have to enter your password every time you click a button.
- **id**: Unique session ID.
- **user_id**: Links back to the `users` table.
- **token_hash**: A secure secret key given to your browser.
- **expires_at**: When your login will automatically expire.

### 3. `youtube_videos` Table
Saves the YouTube videos we collect.
- **video_id**: The unique YouTube ID.
- **title / url**: The video's name and web link.
- **channel_id**: Which channel it came from.
- **description / transcript**: The text summarizing what the video is about.

### 4. `openai_articles` Table
Stores news articles we fetch from the OpenAI blog.
- **guid**: A unique identifier for the article.
- **title / url**: The article's name and web link.
- **description**: A short preview of the text.

### 5. `anthropic_articles` Table
Similar to OpenAI, but stores news from the Anthropic blog.
- Contains the exact same columns as `openai_articles`, plus an extra **markdown** column for the full text formatting.

### 6. `digests` Table
Stores the final AI-generated summaries that we send out in the email.
- **id**: Unique ID for the summary.
- **article_type**: Whether it was a YouTube video, OpenAI article, etc.
- **title / summary**: The name and the short, intelligent summary the AI generated.

---

## The Python Files Behind the Magic

How does Python talk to the database? We use a few dedicated files located in the `app/database/` folder:

- **`models.py`**: This is where we define the 6 tables using Python classes (a library called SQLAlchemy). Instead of writing raw SQL code (like `CREATE TABLE`), we write Python code, and SQLAlchemy translates it.
- **`connection.py`**: Think of this as the bridge. It connects our Python app to the actual PostgreSQL database server using our login credentials.
- **`create_tables.py`**: A simple script you run once to actually build the tables inside the database based on the blueprints in `models.py`.
- **`repository.py`**: This file handles the day-to-day operations: inserting new articles, finding a user by their email, or fetching the latest summaries to show on the web page.
