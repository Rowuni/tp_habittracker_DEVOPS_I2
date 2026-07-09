# tp_habittracker_DEVOPS_I2

This repository contains two things:

1. **A DevOps CI/CD POC** built for the Final Project, it's a complete Jenkins pipeline with dynamic Docker agents, automated tests, deployment, Discord notifications, and Grafana monitoring.
2. **The HabitTracker application**, a Spring Boot + Angular app used as the main project codebase.

The CI/CD demo for the Final Project uses a dedicated lightweight Flask app located in `poc-app/`.

---

## CI/CD Pipeline - Proof of Concept

### Architecture

```
┌─────────────────────────────────────────────────────┐
│  Host machine (Windows + VirtualBox + Vagrant)      │
│                                                     │
│  ┌─────────────────┐   ┌────────────────────────┐   │
│  │  vm-jenkins     │   │  vm-docker             │   │
│  │  192.168.56.10  │   │  192.168.56.11         │   │
│  │                 │   │                        │   │
│  │  Jenkins master │-->│  Docker daemon         │   │
│  │  Ansible        │   │  (TCP 2375)            │   │
│  │  Prometheus     │   │  Build/Test containers │   │
│  │  Grafana        │   │  created & destroyed   │   │
│  └─────────────────┘   │  per pipeline run      │   │
│                        └────────────────────────┘   │
│  ┌─────────────────┐                                │
│  │  vm-app         │                                │
│  │  192.168.56.12  │                                │
│  │                 │                                │
│  │  Production     │                                │
│  │  server         │                                │
│  │  (Flask app)    │                                │
│  └─────────────────┘                                │
└─────────────────────────────────────────────────────┘
```

**Pipeline flow:**
```
GitHub push → Jenkins detects → docker run python:3.11-slim (Build) → destroyed
                              → docker run python:3.11-slim (Test)  → destroyed
                              → SSH deploy to vm-app
                              → HTTP 200 check
                              → Discord notification (success or failure)
```

### Prerequisites

- [VirtualBox](https://www.virtualbox.org/) 7.x
- [Vagrant](https://www.vagrantup.com/) 2.x
- A [Discord](https://discord.com/) server with a webhook URL

### Infrastructure Setup

Each VM has its own folder with a `Vagrantfile`. Start them in order.

#### 1 - vm-jenkins (Jenkins master)

```bash
cd vm-jenkins
vagrant up
vagrant ssh
```

Inside the VM, install Jenkins:

```bash
sudo apt-get update
sudo apt-get install -y openjdk-17-jdk curl gnupg

# Add Jenkins repository
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key \
  | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list

sudo apt-get update
sudo apt-get install -y jenkins

# Install Docker CLI (to reach vm-docker's daemon)
sudo apt-get install -y docker.io
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Jenkins is available at `http://192.168.56.10:8080`.

Get the initial admin password:
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

#### 2 - vm-docker (Docker host for build agents)

```bash
cd vm-docker
vagrant up
vagrant ssh
```

Inside the VM, expose the Docker daemon on TCP:

```bash
sudo apt-get update
sudo apt-get install -y docker.io

# Expose Docker daemon on TCP 2375
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/override.conf > /dev/null <<'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H unix:///var/run/docker.sock -H tcp://0.0.0.0:2375
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```

Verify from vm-jenkins:
```bash
curl http://192.168.56.11:2375/version
```

#### 3 - vm-app (Production server)

```bash
cd vm-app
vagrant up
```

The Vagrantfile automatically installs Python and sets up the server. No manual steps required.

Authorize vm-jenkins's SSH key on vm-app:

```bash
# From vm-jenkins
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa   # if not already done
ssh-copy-id vagrant@192.168.56.12           # password: vagrant

# Verify
ssh vagrant@192.168.56.12 hostname          # should return: bookworm
```

### Jenkins Configuration

#### Global environment variable

**Manage Jenkins → System → Global properties → Environment variables → Add:**

| Name | Value |
|---|---|
| `DOCKER_HOST` | `tcp://192.168.56.11:2375` |

This tells the Docker CLI on vm-jenkins to use vm-docker's daemon, so build containers run on vm-docker.

#### Credentials

Add two credentials in **Manage Jenkins → Credentials → System → Global credentials:**

**1 — SSH key for vm-app deployment**
- Kind: `SSH Username with private key`
- ID: `vm-app-ssh-key`
- Username: `vagrant`
- Private key: paste the content of `~/.ssh/id_rsa` from vm-jenkins

**2 — Discord webhook**
- Kind: `Secret text`
- ID: `discord-webhook`
- Secret: your Discord webhook URL (`https://discord.com/api/webhooks/...`)

To get a Discord webhook: open a channel → **Settings → Integrations → Webhooks → New Webhook** → copy URL.

#### Pipeline job

1. **New Item → Pipeline** → name it `aap-poc-pipeline`
2. **Build Triggers**: check `Poll SCM`, schedule `H/2 * * * *`
3. **Pipeline → Definition**: `Pipeline script from SCM`
4. **SCM**: Git, repository URL: `https://github.com/Rowuni/tp_habittracker_DEVOPS_I2`
5. **Script Path**: `Jenkinsfile.poc`
6. Save

### Running the Pipeline

Click **Build Now** on the `aap-poc-pipeline` job, or push a commit to trigger it automatically.

**Expected output:**

```
[Checkout]              repository found and grabbed.           ✅
[Build]                 docker run python:3.11-slim — Build OK  ✅
[Test]                  2 passed in 0.12s                       ✅
[Deploy]                Application started.                    ✅
[After-Deployment Test] HTTP 200                                ✅
[post/success]          Discord notification sent               ✅
```

### Accessing the Application

Once the pipeline succeeds:

```bash
curl http://192.168.56.12:5000/
curl http://192.168.56.12:5000/health
```

Or open `http://192.168.56.12:5000` in your browser.

### Monitoring (Bonus)

Prometheus scrapes vm-app metrics every 15 seconds. Grafana displays a CPU dashboard and fires a Discord alert when CPU usage exceeds 50%.

**On vm-app** - install node_exporter:
```bash
sudo apt-get install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
```

**On vm-jenkins** - install Prometheus and Grafana:
```bash
sudo apt-get install -y prometheus

sudo tee /etc/prometheus/prometheus.yml > /dev/null <<'EOF'
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: 'vm-app'
    static_configs:
      - targets: ['192.168.56.12:9100']
EOF

sudo systemctl restart prometheus
```

Grafana: `http://192.168.56.10:3000` (admin / admin)
- Add Prometheus datasource: `http://localhost:9090`
- Create alert rule: `100 - (avg(rate(node_cpu_seconds_total{mode="idle", instance="192.168.56.12:9100"}[5m])) * 100)` IS ABOVE `50`
- Contact point: Discord webhook

### Repository Structure

```
tp_habittracker_DEVOPS_I2/
├── poc-app/                  # Flask demo app for the CI/CD pipeline
│   ├── app.py
│   ├── requirements.txt
│   ├── test_app.py
│   └── Dockerfile
├── ansible/                  # Ansible playbooks (Lab 3)
│   ├── inventory.ini
│   ├── playbook.yml
│   └── playbook-nginx.yml
├── backend/                  # HabitTracker Spring Boot backend
├── frontend/                 # HabitTracker Angular frontend
├── Jenkinsfile               # Pipeline for HabitTracker (TP2)
├── Jenkinsfile.ansible       # Ansible CI/CD pipeline (Lab 3)
└── Jenkinsfile.poc           # CI/CD POC pipeline (Final Project)
```

---

## HabitTracker Application

Habit Tracker is a simple full-stack web application for tracking daily habits. Users can create routines, edit them, delete them, mark a habit as completed once per day, view the current streak, and see progress over the last seven days.

The project is intentionally clean and student-friendly: no authentication, no external UI library, clear Spring Boot layers, Angular standalone components, H2 sample data, and focused backend unit tests.

### Technologies Used

- Java 17
- Spring Boot 3
- Spring Web
- Spring Data JPA
- H2 in-memory database
- JUnit 5
- Mockito
- Angular 17
- RxJS
- Plain CSS

### Run the Backend

```bash
cd backend
mvn spring-boot:run
```

API: `http://localhost:8080` — H2 console: `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:habittrackerdb`)

### Run the Frontend

```bash
cd frontend
npm install
npm start
```

Angular app: `http://localhost:4200` — requires the backend running on port `8080`.

### Run Backend Tests

```bash
cd backend
mvn test
```

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/habits` | Get all habits |
| GET | `/api/habits/{id}` | Get one habit by id |
| POST | `/api/habits` | Create a habit |
| PUT | `/api/habits/{id}` | Update a habit |
| DELETE | `/api/habits/{id}` | Delete a habit and its checks |
| POST | `/api/habits/{id}/check` | Mark a habit as completed for today |
| DELETE | `/api/habits/{id}/check/{date}` | Remove a check (`yyyy-MM-dd`) |
| GET | `/api/habits/{id}/streak` | Get the current streak |
| GET | `/api/habits/{id}/stats` | Get streak, completed days, and progression |
