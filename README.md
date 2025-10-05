
# 🐳 Docker Voting App — Compose Practice by Adnan

This project is based on the official Docker example:  
👉 [Docker Samples - Example Voting App](https://github.com/dockersamples/example-voting-app)

All the **application code** comes from that repo —  but the **Docker Compose configuration** (`docker-compose.yml`) is written by **me**  
as part of my DevOps learning journey.

---

## 🎯 Purpose
I created this setup to practice:
- Writing and structuring Docker Compose (version 3.8)
- Managing multi-tier container applications
- Understanding Docker networking (frontend & backend networks)
- Service dependencies using `depends_on`
- Communication via Docker’s internal DNS (`127.0.0.11`)

This is not a production project — it’s a **learning sandbox**  
to solidify my understanding of how containers talk to each other.

---

## ⚙️ How to Run
Clone the repo and start all services with:
```bash
docker compose up --build
````

Once it’s up:

* **Vote App:** [http://localhost:5000](http://localhost:5000)
* **Result App:** [http://localhost:5001](http://localhost:5001)

Use these to see how Redis, PostgreSQL, and worker containers communicate in real time.

---

## 🧩 Project Overview

**Services included:**

* `vote-app` (Python front-end)
* `worker` (background processor)
* `result-app` (Node.js results viewer)
* `redis` (in-memory data store)
* `db` (PostgreSQL database)

**Networks:**

* `frontend-net`
* `backend-net`

---

## 🧠 Note on Repository Structure

I didn’t fork the original Docker repo intentionally.
The official example contains many extra files (CI, config, docs) not required for this practice setup.
So instead of forking, I kept **only the necessary app code** and wrote my **own Compose file**
to focus purely on **Docker Compose networking and multi-service management**.

This way, the repo stays clean and focused on my learning objective.

---

## 🙌 Acknowledgment

Thanks to the Docker team for providing such a great learning example.
It’s a perfect foundation for anyone practicing Docker Compose and container orchestration.



