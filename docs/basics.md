# The Basics: Key Concepts Explained

If you are new to web development, some of the terms we use might sound intimidating. Don't worry! Here is a simple breakdown of the basic concepts used in this project.

## 1. What is Docker?
Imagine you build an app on your computer, but when your friend tries to run it, it crashes because they have a different version of Python or Windows. 
**Docker** solves this. It packages your app and all its exact requirements into a neat little box so it runs perfectly on *any* computer.

### Images vs. Containers
- **Image**: Think of this as the *blueprint* or the installation CD. In our project, we are pulling the official **`postgres:17`** image, which is the blueprint for a PostgreSQL database version 17.
- **Container**: This is the *actual running house* built from the blueprint. When you run Docker, it takes the image and spins up a live, running container on your machine.

### How are we using Docker?
We use Docker to run our PostgreSQL database. Instead of manually downloading and installing database software on your PC, we use a file called `docker-compose.yml`. By simply running `docker-compose up -d` in your terminal, Docker automatically downloads the `postgres:17` image and starts the database container in the background.

---

## 2. Important AI & Tech Terms

### What is OpenAI?
OpenAI is the famous artificial intelligence research company that created **ChatGPT**. In our app, we do two things with them:
1. We read their public blog to get AI news.
2. We use their powerful AI system (via an API Key) to read long articles and write short, smart summaries for us.

### What is Anthropic?
Anthropic is another leading AI company, famous for their AI model named **Claude** (a major competitor to ChatGPT). Our app scrapes the Anthropic official blog to keep you updated on their latest announcements.

### What is an RSS Feed?
RSS stands for "Really Simple Syndication." Instead of you visiting 10 different websites every morning to see if they posted new articles, an RSS feed is a special hidden page on a website that broadcasts new posts in a simple text format. Our app reads these RSS feeds to automatically know when OpenAI or Anthropic posts a new article!
