
# 🐳 Dockerized Flask App on AWS EC2

A simple Flask web application containerized with Docker and deployed on an Ubuntu EC2 instance.
Built as part of my Cloud & DevOps hands-on practice (Class 4: Docker & Containerization).

---
**LinkedIN Post** [Here](https://lnkd.in/p/d3jTk93n)


## 📌 Overview

This project demonstrates the complete container workflow:

1. Write a small Flask application
2. Package it into a Docker image using a `Dockerfile`
3. Run it as a container on an AWS EC2 instance
4. Access it from the browser through the instance's public IP

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.12 | Application language |
| Flask 3.0.3 | Lightweight web framework |
| Docker | Containerization |
| AWS EC2 (Ubuntu) | Cloud host |
| GitHub | Version control |

## 📁 Project Structure

```
flask-docker/
├── app.py              # Flask application
├── requirements.txt    # Python dependencies
├── Dockerfile          # Image build instructions
├── screenshots/        # Proof of deployment
└── README.md
```

## 📄 Files

**app.py**
```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Flask running inside Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**requirements.txt**
```
Flask==3.0.3
```

**Dockerfile**
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

## 🚀 How to Run

### 1. Install Docker on Ubuntu EC2
```bash
sudo apt update && sudo apt install docker.io -y
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

### 2. Clone the repository
```bash
git clone https://github.com/<your-username>/flask-docker.git
cd flask-docker
```

### 3. Build the image
```bash
docker build -t flask-app:1.0 .
```

### 4. Run the container
```bash
docker run -d -p 5000:5000 --name flask-web flask-app:1.0
docker ps
```

### 5. Open port 5000
In the EC2 security group, add an inbound rule: **Custom TCP, port 5000**, source **My IP**.

### 6. Access the app
```
http://<EC2-public-IP>:5000
```

## 📸 Screenshots

### Running container (`docker ps`)
<img width="1660" height="366" alt="docker ps output" src="https://github.com/user-attachments/assets/1aeb1ec4-03ea-4ff2-a1f6-8748016f6013" />

### App running in the browser
<img width="1920" height="972" alt="app running in browser" src="https://github.com/user-attachments/assets/9c4acd3d-316a-422f-80fe-7b41f16c930d" />


## 🧰 Troubleshooting

| Problem | Fix |
|---------|-----|
| Container exits immediately | Check errors with `docker logs flask-web` |
| Connection refused | Make sure Flask runs with `host="0.0.0.0"` |
| Browser times out | Add port 5000 to the security group inbound rules |
| Container name already in use | `docker rm -f flask-web`, then run again |
| Permission denied on Docker socket | Log out and SSH back in after `usermod` |

## 💡 Key Learnings

- **Image vs. container:** an image is a read-only template; a container is a running instance of it.
- **Port mapping** (`-p host:container`) exposes the app running inside the container to the outside world.
- **Layer caching:** copying `requirements.txt` before the source code speeds up rebuilds.
- Flask must bind to `0.0.0.0` to be reachable from outside the container.
- Containers make apps portable: the same image runs the same way on any machine with Docker.

## 🙏 Acknowledgments

Thanks to **Pak-Japan Centre**, **Plus W**, and Hafiz Muhammad Umair Munir for the hands-on Cloud & DevOps training.
