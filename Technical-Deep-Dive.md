🛠 **Technical Deep Dive: Asynchronous Sentiment Analysis**

> This page explains the architectural design behind the Flights App's sentiment analysis engine, utilizing Django, Redis, and Celery.


🏗 **Architecture Overview**

> The system follows a "**Producer-Consumer**" pattern. This ensures that heavy AI model processing (even "**Fast**" models like DistilBERT) never blocks the user from receiving an immediate response from the web server.

🔄 **The Task Pipeline**

1. Task Production (Django)

When a user submits a review via the ReviewViewSet, the application does not wait for the AI result. Instead:

> The review text is saved to the Database.

> A task "envelope" containing the review_id is sent to Redis.

> The user receives a 201 Created status immediately.

2. The Message Broker (Redis)

_Redis acts as the temporary storage for tasks. It holds the queue of reviews waiting to be processed by the AI. This allows the system to handle sudden spikes in traffic without crashing._

3. Task Execution (Celery Workers)

The Celery Worker is a separate process that:

> * Picks up the review_id from Redis.

> * Queries the database for the review text.

> * Sends the text to the FastAPI Sentiment Service.

> * Updates the Django database with the resulting sentiment_label and score.

⏱ Scheduled Tasks (Celery Beat)

> * In addition to on-demand analysis, the system uses Celery Beat to manage periodic maintenance and reporting.

> * Hourly Cleanup/Report: Every hour, a task triggers to aggregate sentiment data into the SentimentReport table.

> * Scheduling Logic: Controlled via timedelta in settings.py, allowing for precise control over dashboard update frequencies.

📊 Performance Monitoring

We use Flower to monitor the health of this pipeline. Key metrics tracked include:

> _Task Latency_: How long a review sits in the queue before being processed.

> _Success Rate_: Monitoring for API timeouts or model failures.

> _Worker Load:_ Ensuring the CPU isn't overwhelmed during high-traffic periods.
