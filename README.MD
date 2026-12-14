# AccuKnox Solution Engineer Trainee Assignment — Problem Statement 2

## Objective

Set up a local Kubernetes cluster using **kind** on an AWS EC2 instance, deploy the **Damn Vulnerable Web Application (DVWA)** from `cytopia/docker-dvwa`, and demonstrate three attack surfaces with supporting proof.

## Technology Stack

- AWS EC2 (Ubuntu)
- Docker
- kind (Kubernetes in Docker)
- kubectl
- `cytopia/docker-dvwa` Kubernetes manifests


## Step 1: AWS EC2 and Tool Setup

### Launch an EC2 Instance

Created an Ubuntu EC2 instance on AWS with the instance type `t3.medium`.

### Configure Security Group Inbound Rules

| Port | Protocol | Source | Purpose |
|---|---|---|---|
| `22` | SSH | My IP | Connect to the instance through a terminal |
| `8000` | Custom TCP | My IP | Access the DVWA application in a browser |

### Install Required Tools on EC2
``` bash
sudo apt-get update && sudo apt-get install -y docker.io git curl
sudo usermod -aG docker $USER && newgrp docker

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
```

## Step 2: Create the kind Kubernetes Cluster

### Why Port Mapping Is Needed

kind runs Kubernetes nodes inside Docker containers on the EC2 instance. The configuration below maps port `8000` on the EC2 host to port `31657` in the kind control-plane container.

### Create the Cluster Configuration

```bash
cat <<EOF > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 31657
    hostPort: 8000
    protocol: TCP
EOF
```

### Create the Cluster and Check Its Status
```bash
kind create cluster --name accuknox-dvwa --config kind-config.yaml
kubectl get nodes
```

**Result:** The single-node kind cluster started successfully, and the node reached the `Ready` state.

![Screenshot 01: kind cluster ready](Task-2/images/kind-cluster.png)

_The screenshot shows the `kind create cluster` command and `kubectl get nodes` output with the node in the `Ready` state._

## Step 3: Deploy DVWA on Kubernetes

### Clone the Repository and Apply the Kubernetes Manifests

Clone the `cytopia/docker-dvwa` repository, navigate to its `k8s/` directory, and apply the Kubernetes manifests:

```bash
git clone https://github.com/cytopia/docker-dvwa.git
cd docker-dvwa/k8s/
kubectl apply -f .
```
**Result:** The DVWA web pod and MariaDB database pod reached the `Running` state.

![Screenshot 02: DVWA pods](Task-2/images/dvwa-get-pods.png)

![DVWA Services](Task-2/images/dvwa-get-svc.png)

_The screenshots show the running application and database pods and the DVWA services. The application is exposed by NodePort `31657`, mapped to host port `8000`._


## Step 4: Initial App Setup in the Browser

### Open the Application

Visit the following address in a browser, replacing `<EC2-PUBLIC-IP>` with the EC2 instance’s public IP address:

    http://<EC2-PUBLIC-IP>:8000

### Log In and Reset the Database

Log in with the default credentials:

- **Username:** `admin`
- **Password:** `password`

![DVWA Login Page](Task-2/images/dvwa-login-page.png)

_The DVWA login page is ready for the default credentials shown above._

Select **Create / Reset Database**, then log in again.

### Set the DVWA Security Level

Open **DVWA Security** from the left-hand menu, select **Low**, and click **Submit** so the three vulnerabilities can be tested in the lab.

![DVWA Security Level](Task-2/images/dvwa-security-low.png)

_The DVWA security level is set to Low to enable the three vulnerability demonstrations._


## Step 5: Demonstrate Three Attack Surfaces

### Attack 1: Command Injection (OS Command Execution)

* **Where:** Left Menu -> **Command Injection**[cite: 3]
* **Normal Working:** Takes an IP address (like `127.0.0.1`) and runs a basic ping test[cite: 3].
* **Why It Breaks:** The backend PHP code (`low.php`) directly joins user input into `shell_exec('ping -c 4 ' . $target)` without any checking or filtering[cite: 4].
* **Payload Used:**

```text
127.0.0.1; id && cat /etc/passwd
```

* **What Happened:** After pinging localhost, the container ran `id` (showing `uid=33(www-data)`) and dumped the entire `/etc/passwd` file of the container on screen[cite: 3, 4].

![Attack 1 Command Injection](Task-2/images/attack1-cmd-injection.png)

---


### Attack 2: SQL Injection (Database Bypass & Data Dump)

* **Where:** Left Menu -> **SQL Injection**[cite: 3]
* **Normal Working:** Takes a numeric User ID (like `1`) and shows that single user's first name and surname[cite: 3].
* **Why It Breaks:** The PHP code puts `$id` straight inside single quotes in the SQL query (`SELECT first_name, last_name FROM users WHERE user_id = '$id';`) without prepared statements[cite: 4].
* **Payload Used:**

```sql
' OR '1'='1
```

* **What Happened:** The single quote closed the query early, and `OR '1'='1` made the condition `TRUE` for every row—dumping all 5 users (`admin`, `Gordon Brown`, `Hack Me`, `Pablo Picasso`, `Bob Smith`) from the database[cite: 3, 4].

![Attack 2 SQL Injection](Task-2/images/attack2-sql-injection.png)

---


### Attack 3: Reflected Cross-Site Scripting (XSS)

* **Where:** Left Menu -> **XSS (Reflected)**[cite: 3]
* **Normal Working:** Asks `"What's your name?"` and prints `Hello <name>` back on the webpage[cite: 3].
* **Why It Breaks:** The PHP code prints `$_GET['name']` straight into the HTML page without encoding `<` or `>` characters, so the browser treats user text as live JavaScript code[cite: 4].
* **Payload Used:**

```html
<script>alert('Hacked_Session_Cookie: ' + document.cookie)</script>
```

* **What Happened:** The browser executed the script and popped up an alert box exposing the user's active session cookie (`PHPSESSID`), which an attacker can steal to hijack the login session[cite: 3, 4].

![Attack 3 Reflected XSS](Task-2/images/attack3-reflected-xss.png)

---
## Step 6: How AccuKnox (KubeArmor) Stops This

* **The Gap in AppSec Alone:** SQLi and XSS happen at the application/browser layer, whereas **Command Injection** crosses into the Linux container OS by spawning shell processes (`/bin/sh`, `id`, `cat`)[cite: 4].
* **Zero-Trust Runtime Protection with AccuKnox:** Even before developers fix the buggy PHP code, deploying an **AccuKnox KubeArmor Policy** on the `dvwa` pod blocks unauthorized process execution (like `/bin/sh` or `/bin/cat`) and blocks read access to sensitive files (`/etc/passwd`) directly at the Linux kernel level using eBPF and LSMs[cite: 3, 4].
* **Impact:** The moment the attacker clicks Submit in Attack 1, KubeArmor blocks the shell execution inline—stopping data theft and reverse shells in real time[cite: 3, 4].


