Runbook: DVWA Deployment on Kubernetes Using Kind
1. Project Overview

Project: Deploy Damn Vulnerable Web Application (DVWA) on a local Kubernetes cluster.

Repository: https://github.com/cytopia/docker-dvwa

Infrastructure:

Cloud Provider: AWS EC2
Operating System: Ubuntu
Kubernetes Distribution: Kind (Kubernetes in Docker)
Container Runtime: Docker
Application: DVWA
Database: MariaDB/MySQL
Application Exposure: Kubernetes NodePort with Kind port mapping

Objective:

Deploy DVWA inside a Kubernetes cluster, access the application through the EC2 public IP, and demonstrate three web application security vulnerabilities.

2. Initial Architecture

The deployment consists of the following components:

AWS EC2 Ubuntu instance acting as the host.
Kind Kubernetes cluster running inside Docker.
DVWA application pod.
MariaDB database pod.
Kubernetes Services for application and database communication.
Application traffic flow

Browser → EC2 Public IP:8000 → Kind NodePort mapping → Kubernetes NodePort:31657 → DVWA Pod:80.

DVWA connects to MariaDB internally through the Kubernetes Service:

dvwa-mysql-service:3306

3. Kubernetes Cluster Configuration

Created the Kind configuration file named kind-config.yaml.

yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 31657
    hostPort: 8000
    protocol: TCP


Created the Kubernetes cluster:

bash
kind create cluster --config kind-config.yaml


Verified the cluster:

bash
kubectl get nodes

4. DVWA Application Deployment

Cloned the provided repository:

bash
git clone https://github.com/cytopia/docker-dvwa
cd docker-dvwa/k8s


Deployed the application using the Kubernetes manifests:

bash
kubectl apply -f .


Verified the pods:

bash
kubectl get pods -o wide


Verified the services:

bash
kubectl get svc


The deployment created:

dvwa-web: DVWA application pod.
dvwa-mysql: MariaDB database pod.
dvwa-web-service: Application Service.
dvwa-mysql-service: Database Service.
5. Issues Encountered and Troubleshooting
Issue 1: DVWA application was not accessible through the EC2 public IP

Problem:

Initially, the application could not be accessed using:

http://EC2_PUBLIC_IP:8000

Investigation:

Checked the Kubernetes Services:

bash
kubectl get svc


Initial output showed:

text
dvwa-web-service   LoadBalancer   ...   8081:31657/TCP


After recreating the cluster and deploying the application, the NodePort changed to 32459.

However, the Kind configuration still mapped port 31657.

Root Cause:

There was a mismatch between the Kubernetes NodePort and the Kind container port mapping.

Resolution:

Updated the Service to use NodePort 31657 to match the existing Kind configuration.

Verified the mapping:

bash
docker port kind-control-plane


Expected mapping:

text
31657/tcp -> 0.0.0.0:8000


Also ensured inbound TCP port 8000 was allowed in the AWS EC2 Security Group.

Issue 2: DVWA login page kept refreshing

Problem:

After entering the default credentials:

Username: admin
Password: password

The application redirected back to the login page.

Investigation:

Checked the DVWA application logs:

bash
kubectl logs deployment/dvwa-web --tail=100


Checked the database logs:

bash
kubectl logs deployment/dvwa-mysql --tail=50


The database logs confirmed:

text
mysqld: ready for connections.


This established that MariaDB had started successfully.

Checked the application environment variables:

bash
kubectl exec deployment/dvwa-web -- env | grep -E 'DB_|MYSQL'


The application had the expected database configuration:

text
MYSQL_HOSTNAME=dvwa-mysql-service
MYSQL_DATABASE=dvwa
MYSQL_USERNAME=dvwa
MYSQL_PASSWORD=p@ssword


Root Cause Investigation:

Inspected PHP session configuration and the DVWA application code.

Located the relevant file:

text
/var/www/html/dvwa/includes/dvwaPage.inc.php


Found the following code:

php
session_set_cookie_params([
    'lifetime' => $maxlifetime,
    'path' => '/',
    'domain' => $_SERVER['HTTP_HOST'],
    'secure' => $secure,
    'httponly' => $httponly,
    'samesite' => $samesite
]);


The HTTP_HOST value included the port number:

text
54.87.142.121:8000


This resulted in an invalid cookie domain attribute.

Resolution:

Backed up the original file:

bash
kubectl exec deployment/dvwa-web -- sh -c \
'cp /var/www/html/dvwa/includes/dvwaPage.inc.php /tmp/dvwaPage.inc.php.bak'


Removed the incorrect cookie domain configuration:

bash
kubectl exec deployment/dvwa-web -- sed -i \
"/'domain' => \$_SERVER\\['HTTP_HOST'\\],/d" \
/var/www/html/dvwa/includes/dvwaPage.inc.php


After the modification, PHP generated a host-only session cookie instead of using the port-containing domain.

Verified the HTTP response:

bash
curl -sS -D - -o /dev/null \
http://54.87.142.121:8000/login.php


Confirmed that the response included a PHPSESSID cookie without the invalid domain attribute.

Cleared the browser cookies and retried the login.

Issue 3: DVWA redirected to setup.php after login

Problem:

After correcting the PHP session cookie issue, the application redirected to:

text
http://54.87.142.121:8000/setup.php


Investigation:

Identified that DVWA database initialization was required.

Resolution:

Opened the DVWA setup page:

text
http://54.87.142.121:8000/setup.php


Used the Create / Reset Database option to initialize the DVWA database.

After successful initialization, returned to the login page and authenticated using the default credentials.

Result:

Successfully accessed the DVWA application dashboard.

6. Final Verification

Verified the Kubernetes pods:

bash
kubectl get pods


Expected:

text
dvwa-mysql   1/1   Running
dvwa-web     1/1   Running


Verified Kubernetes Services:

bash
kubectl get svc


Verified application access through:

text
http://EC2_PUBLIC_IP:8000


Verified successful DVWA login.

7. Security Demonstration Plan

After deployment and successful authentication, the following three vulnerability modules are used for the assignment demonstration:

No.	Vulnerability	DVWA Module	Security Impact
1	Command Injection	Command Injection	Unsafe operating-system command execution
2	SQL Injection	SQL Injection	Unauthorized database information disclosure
3	Reflected XSS	XSS (Reflected)	Execution of untrusted JavaScript in the browser

All demonstrations are performed against the intentionally vulnerable DVWA application deployed in the isolated lab.

Screenshots and a 1–2 minute screen recording are collected as evidence.

8. Cleanup

After completing the demonstrations:

Save all screenshots and screen recordings locally.
Preserve any required Kubernetes manifests and deployment evidence.
Stop or terminate the EC2 instance according to the assignment requirements.
Ensure the intentionally vulnerable application is no longer publicly accessible.
9. Conclusion

Successfully deployed DVWA using Kind Kubernetes on an AWS EC2 Ubuntu instance.

During deployment, three major issues were encountered:

Kubernetes NodePort and Kind port mapping mismatch.
Incorrect PHP session cookie domain configuration causing login problems.
DVWA database initialization required before accessing the application dashboard.

These issues were investigated using Kubernetes commands, container logs, PHP configuration checks, and HTTP response headers.

After applying the corrections and initializing the database, DVWA became accessible and authentication worked successfully.

The environment was then ready for the three required web application vulnerability demonstrations.

Note: The PHP cookie configuration change was made directly inside the running pod. It must be incorporated into a persistent image or deployment customization before recreating the pod or cluster.