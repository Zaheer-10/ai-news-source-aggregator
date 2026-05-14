# Application Workflow

How does data move from the moment you click a button to the final result? Here is the step-by-step journey of our application, written simply for students.

## The Big Picture
Our application has two main parts:
1. **Frontend (UI)**: The visual web page (HTML/CSS/JavaScript) you see in your browser.
2. **Backend (API)**: The brain of the app written in Python (using a framework called FastAPI) that runs on the server.

---

## The "Run Pipeline" Workflow

When you are logged into the app and click the **"Run Pipeline"** button on the dashboard, here is exactly what happens behind the scenes:

### Step 1: The Request (Frontend to Backend)
Your web browser sends a message (an HTTP POST request) to the backend at a specific URL: `/api/pipeline/run`. It's like placing an order at a restaurant.

### Step 2: The Background Task Starts
The backend receives your order. Because gathering news takes a long time (sometimes minutes), the backend doesn't make your browser freeze and wait. Instead, it tells a "Background Task" to start doing the heavy lifting, and immediately tells your browser: *"Okay, I've started the job!"*

### Step 3: Fetching the Data (Scraping)
Behind the scenes, the Python backend starts visiting the internet:
- It checks YouTube for new videos from specific channels.
- It checks the OpenAI and Anthropic RSS feeds for new blog posts.
It downloads all this fresh content.

### Step 4: AI Processing
The app then takes these long articles and video transcripts and sends them to an Artificial Intelligence (like ChatGPT). It asks the AI: *"Please summarize this into a short, easy-to-read paragraph."*

### Step 5: Saving to the Database
Once the AI returns the nice summaries, our app saves them into our PostgreSQL database (specifically into the `digests` table) so we never lose them.

### Step 6: Emailing the Digest
The app gathers all the new summaries it just saved and formats them into a beautiful email. It then sends that email directly to your inbox!

### Step 7: Updating the User Interface (UI)
While all this is happening, your web browser is occasionally asking the backend: *"Are you done yet?"* (via `/api/pipeline/status`).
Once the backend says *"I'm finished!"*, your browser automatically fetches the newly saved summaries from the database (via `/api/articles`) and displays them neatly on your screen.
