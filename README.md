# Room Booking Management System on Kubernetes

Final project for **CLD 376 - Cloud Native Development** (American University of Phnom Penh, Fall 2026).

A backend-only room booking system made of seven Node.js microservices, deployed on a Kubernetes cluster (Minikube) with YAML files only. Clients reach the system through one domain name (`roomy.com`), an NGINX Ingress and an API Gateway that checks a JWT and the user's role. All data is stored in MongoDB Atlas (cloud database, no database container).

**Members:** CHAN Natalie (2024328), CHY Singmey (2024547)
**Professor:** Chandan Mukherjee

This project continues our midterm, which ran the same services with Docker Compose on three AWS EC2 instances behind an Nginx load balancer.

---

## Contents

1. [Architecture](#architecture)
2. [Microservices](#microservices)
3. [Project structure](#project-structure)
4. [Prerequisites](#prerequisites)
5. [Deployment steps](#deployment-steps)
6. [Testing with Postman](#testing-with-postman)
7. [API reference](#api-reference)
8. [Fanout DNS](#fanout-dns)
9. [Shared volume and logs](#shared-volume-and-logs)
10. [Useful commands](#useful-commands)
11. [Troubleshooting](#troubleshooting)
12. [Security notes](#security-notes)

---

## Architecture

```
Client (Postman / browser)  -->  http://roomy.com
        |
        v
NGINX Ingress (host roomy.com, fanout by path)
   |-- /reg /auth /room /booking /payment /notification  -->  API Gateway Service (2 Pods, port 5000)
   |-- /logs                                              -->  booking-logs Service (log viewer)
        |
        v
API Gateway: verifies the JWT, checks the role, forwards by Service name
        |
        v
Registration :5001   Login :5002   Room :5003   Booking :5004 (2 Pods)   Payment :5005   Notification :5006
        |
        v
MongoDB Atlas (cloud database)

All 7 Deployments mount one PersistentVolumeClaim (app-logs-pvc) and write their logs to it.
The log-viewer container in the Booking Pods reads the same volume.
```

| Requirement | How it is met |
| --- | --- |
| Kubernetes, YAML files only | Everything is created with `kubectl apply -f k8s/` |
| Multiple Pods | 9 Pods (Gateway x2, Booking x2, five single-replica services) |
| All requests through the API Gateway | All API paths go from the Ingress to the gateway. All Services are ClusterIP. |
| Cloud database | MongoDB Atlas, no database container |
| Fanout DNS | One domain, `roomy.com`, with several paths on one Ingress |
| Kubernetes volume shared by containers | PVC `app-logs-pvc` mounted by all services and by the log-viewer container |
| Local deployment | Minikube with `minikube tunnel` |

Kubernetes objects: 7 Deployments, 8 Services, 1 Ingress, 1 Secret, 1 ConfigMap (plus a log-viewer ConfigMap), 1 PersistentVolumeClaim, 9 Pods.

---

## Microservices

| Service | Port | Gateway prefix | Replicas | Collection | Purpose |
| --- | --- | --- | --- | --- | --- |
| API Gateway | 5000 | `/` (entry point) | 2 | none | JWT check, role check, routing |
| Registration | 5001 | `/reg` | 1 | `person_collections` | Register users |
| Login | 5002 | `/auth` | 1 | `person_collections` | Check credentials, issue JWT |
| Room | 5003 | `/room` | 1 | `rooms` | Manage rooms |
| Booking | 5004 | `/booking` | 2 | `room_booking_service` | Book rooms, calls Room, Payment, Notification |
| Payment | 5005 | `/payment` | 1 | `payments` | Simulated payments and refunds |
| Notification | 5006 | `/notification` | 1 | `notifications` | Booking result messages |

Roles are **Admin** and **User**. The gateway removes the prefix before forwarding, so `/room/addroom` reaches the Room service as `/addroom`.

---

## Project structure

```
.
|-- API-Gateway_Microservice/
|-- Registration_Microservice/
|-- Authentication_Microservice/      (Login service)
|-- Room_Microservice/
|-- Booking_Microservice/
|-- Payment_Microservice/
|-- Notifications_Microservice/
|-- k8s/
|   |-- 00-config.example.yaml        (Secret + ConfigMap template, copy it, see below)
|   |-- log-pvc.yaml                  (PersistentVolumeClaim)
|   |-- log-viewer-conf.yaml          (nginx config for the log viewer)
|   |-- api-gateway.yaml
|   |-- registration.yaml
|   |-- login.yaml
|   |-- room.yaml
|   |-- booking.yaml                  (2 containers: booking + log-viewer)
|   |-- payment.yaml
|   |-- notification.yaml
|   `-- ingress.yaml
`-- README.md
```

Each service folder contains its code, `dbconnect.js`, the schema, `logger.js`, a `Dockerfile` and a `.dockerignore`.

---

## Prerequisites

- Docker Desktop (running)
- Minikube and kubectl
- A MongoDB Atlas cluster, with Network Access allowing your IP (or `0.0.0.0/0` for a class demo)
- Postman
- Windows: permission to edit the hosts file (Notepad as administrator)

---

## Deployment steps

All commands run from the project root in PowerShell.

### 1. Start Minikube and enable the Ingress controller

```powershell
minikube start
minikube addons enable ingress
minikube dashboard        # optional, opens the dashboard
```

### 2. Create your Secret file

The real database URI and JWT secret are **not** stored in this repository. Copy the template and fill in your own values:

```powershell
Copy-Item k8s\00-config.example.yaml k8s\00-config.yaml
```

Then edit `k8s/00-config.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: room-booking-secret
type: Opaque
stringData:
  MONGO_URI: "<your-mongodb-atlas-uri>"
  JWT_SECRET: "<your-jwt-secret>"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: room-booking-config
data:
  REG_URL: "http://registration:5001"
  LOGIN_URL: "http://login:5002"
  ROOM_URL: "http://room:5003"
  BOOKING_URL: "http://booking:5004"
  PAYMENT_URL: "http://payment:5005"
  NOTIF_URL: "http://notification:5006"
```

`k8s/00-config.yaml` is listed in `.gitignore`. Never commit it.

### 3. Build the images and load them into Minikube

The Deployments use the image names `singmeychy/roomy-<service>:1.0` with `imagePullPolicy: IfNotPresent`, so the images must exist inside Minikube.

```powershell
$svc = [ordered]@{
  'API-Gateway_Microservice'='gateway'
  'Registration_Microservice'='registration'
  'Authentication_Microservice'='login'
  'Room_Microservice'='room'
  'Booking_Microservice'='booking'
  'Payment_Microservice'='payment'
  'Notifications_Microservice'='notification' }
foreach ($f in $svc.Keys) {
  $n = $svc[$f]
  docker build -t singmeychy/roomy-${n}:1.0 .\$f
  minikube image rm docker.io/singmeychy/roomy-${n}:1.0
  minikube image load singmeychy/roomy-${n}:1.0
}
minikube image ls | Select-String roomy
```

All seven images must be listed. After changing code, repeat this step and then run `kubectl rollout restart deployment <name>`.

### 4. Apply the YAML files

```powershell
kubectl apply -f k8s\00-config.yaml
kubectl apply -f k8s\
kubectl get pods
```

Wait until all Pods are `Running` (the Booking Pods show `2/2`). Check the claim and the Ingress:

```powershell
kubectl get pvc          # app-logs-pvc must be Bound
kubectl get ingress
```

### 5. Map the domain name

Add this line to `C:\Windows\System32\drivers\etc\hosts` (Notepad as administrator):

```
127.0.0.1 roomy.com
```

### 6. Start the tunnel

In a separate PowerShell **as administrator**, and leave it open:

```powershell
minikube tunnel
```

### 7. Test

```powershell
curl.exe http://roomy.com/booking/health
```

---

## Testing with Postman

Create a collection with these variables:

| Variable | Value |
| --- | --- |
| `baseUrl` | `http://roomy.com` |
| `adminToken` | token from the admin login |
| `userToken` | token from the user login |

Send the token in the **Authorization** tab, type **Bearer Token**.

Suggested order:

1. `POST {{baseUrl}}/reg/userregister` to create an admin and a user
2. `POST {{baseUrl}}/auth/login` as admin and as user, save the tokens
3. `POST {{baseUrl}}/room/addroom` (admin), copy the room `_id`
4. `GET {{baseUrl}}/room/viewrooms` (user)
5. `POST {{baseUrl}}/booking/bookroom` (user). Payment is simulated and random, so repeat until you get both a success (201) and a failure (402).
6. `GET` my bookings, payments and notifications (user), and the `all...` versions (admin)
7. `PUT {{baseUrl}}/booking/cancelbooking/<id>` and `PUT {{baseUrl}}/payment/refund/<id>`

Security tests:

| Test | Expected |
| --- | --- |
| Login with a wrong password | 400 Invalid email or password |
| `GET /room/viewrooms` with no token | 401 Please send token |
| Any protected route with token `abc123` | 403 Invalid token |
| `POST /room/addroom` with the user token | 403 Unauthorized: role not allowed |
| `POST /booking/bookroom` with the admin token | 403 Unauthorized: role not allowed |
| `POST /payment/paymentprocess` with the user token | 403 (internal route, blocked at the gateway) |
| Same booking twice | 409 Room is already booked for these dates |

Use the room's `_id` (the long id), not the room number, in `roomId` and in the URLs.

---

## API reference

Access levels: **Public** (no token), **User**, **Admin**, **Internal** (called only by another service, blocked at the gateway).

| Method | URL | Access | Description |
| --- | --- | --- | --- |
| GET | `/booking/health` | Public | Shows which Booking Pod answered and a shared visit counter |
| POST | `/reg/userregister` | Public | Register a user |
| POST | `/auth/login` | Public | Login, returns a JWT valid for 24 hours |
| POST | `/room/addroom` | Admin | Add a room |
| GET | `/room/viewrooms` | Admin, User | List rooms (users see available rooms) |
| GET | `/room/viewroom/:id` | Admin, User | One room |
| PUT | `/room/updateroom/:id` | Admin | Update a room |
| DELETE | `/room/deleteroom/:id` | Admin | Delete a room |
| POST | `/booking/bookroom` | User | Book a room (checks overlaps, calls Payment and Notification) |
| GET | `/booking/mybookings` | User | Own bookings |
| GET | `/booking/allbookings` | Admin | All bookings |
| PUT | `/booking/cancelbooking/:id` | User (own), Admin | Cancel a booking |
| DELETE | `/booking/deletebooking/:id` | Admin | Delete a booking record |
| GET | `/payment/mypayments` | User | Own payments |
| GET | `/payment/allpayments` | Admin | All payments |
| PUT | `/payment/refund/:id` | Admin | Refund a successful payment |
| POST | `/paymentprocess` | Internal | Simulated payment, called by Booking |
| GET | `/notification/mynotifications` | User | Own notifications |
| GET | `/notification/allnotifications` | Admin | All notifications |
| DELETE | `/notification/deletenotification/:id` | Admin | Delete a notification |
| POST | `/sendnotification` | Internal | Store a notification, called by Booking |

Every service also has `GET /health`, used by the Kubernetes probes.

### Booking workflow

1. The user sends `POST /booking/bookroom` with `roomId`, `checkIn` and `checkOut`.
2. Booking asks the Room service for the room and checks that it is available.
3. Booking rejects the request with `409` if the room has a PENDING or CONFIRMED booking for overlapping dates.
4. Booking saves the booking as PENDING with the nights and the total price.
5. Booking calls the Payment service, which returns Success or Failure.
6. Booking sets the status to CONFIRMED or FAILED and calls the Notification service.
7. The response is `201` for Success and `402` for Failure.

---

## Fanout DNS

One domain, `roomy.com`, fans out by path on one NGINX Ingress (`ingress.yaml`):

| Path | Backend Service |
| --- | --- |
| `/reg`, `/auth`, `/room`, `/booking`, `/payment`, `/notification` | `gateway:5000` |
| `/logs` | `booking-logs:80` (read-only log viewer) |

The gateway then routes each API request to the right microservice by Service name, for example `http://room:5003`. All Services are `ClusterIP`, so nothing except the Ingress is reachable from outside the cluster.

```powershell
kubectl get ingress
kubectl describe ingress roombooking-ingress
```

---

## Shared volume and logs

A PersistentVolumeClaim named `app-logs-pvc` (1Gi, ReadWriteOnce) is mounted at `/var/log/app` by all seven Deployments. Every service has a `logger.js` that writes one line for each request (except `/health`) to:

- its own file, for example `gateway.log`, `room.log`, `booking.log`
- one shared file, `all.log`, which contains the messages of every service

The Booking Pods have a second container, `log-viewer` (`nginx:alpine`), that mounts the same volume read-only and serves the files. `fsGroup: 1000` lets the non-root `node` user write to the volume.

### Read the logs in Postman or the browser

```
GET http://roomy.com/logs/            list of all log files
GET http://roomy.com/logs/all.log     every service's messages in one file
GET http://roomy.com/logs/gateway.log
GET http://roomy.com/logs/booking.log
```

### Read the logs in the terminal

```powershell
kubectl get pods -l app=booking
kubectl exec <booking-pod> -c booking -- cat /var/log/app/booking.log
kubectl exec <booking-pod> -c log-viewer -- cat /usr/share/nginx/html/logs/booking.log
kubectl exec <booking-pod> -c log-viewer -- tail -f /usr/share/nginx/html/logs/all.log
```

The two `cat` commands print the same lines, which shows that two containers share one volume.

Example line:

```
2026-11-26T10:13:19.878Z [booking/booking-596485ddfd-77g6d] PUT /cancelbooking/6b08... -> 200 (100ms) user=sarah@gmail.com
```

Because the logs are on a PVC, they survive Pod restarts.

---

## Useful commands

```powershell
kubectl get deployments
kubectl get pods -o wide
kubectl get svc
kubectl describe pod <pod-name>
kubectl logs <pod-name>                      # add -c booking for the Booking Pods
kubectl logs -l app=booking -c booking --prefix --tail 10
kubectl rollout restart deployment <name>
kubectl scale deployment booking --replicas=3
kubectl delete pod <pod-name>                # Kubernetes recreates it (self-healing)
minikube stop
```

---

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `ImagePullBackOff` | The image is not inside Minikube. Run `minikube image load` for it, then `kubectl rollout restart deployment <name>`. |
| `CreateContainerConfigError` | The Secret or ConfigMap is missing. Check `kubectl get secret room-booking-secret` and `kubectl get configmap room-booking-config`. |
| `CrashLoopBackOff` | Read `kubectl logs <pod>`. Usually a MongoDB connection problem (check the URI and Atlas Network Access) or a missing environment variable. |
| `roomy.com` does not open | Check the hosts line `127.0.0.1 roomy.com` and that `minikube tunnel` is running as administrator. |
| 502 Service unavailable from the gateway | A Service name does not match the ConfigMap URL, or the target Pod is not ready. Check `kubectl get svc` and `kubectl get pods`. |
| `/var/log/app` missing in a Pod | That Deployment has no volume. Check its YAML for `volumes`, `volumeMounts` and `fsGroup`, then apply it again. |
| `403 Forbidden` on `/logs` | You requested the folder without the listing config. Apply `log-viewer-conf.yaml` and `booking.yaml`, or request a file such as `/logs/all.log`. |
| Old behaviour after a rebuild | Minikube kept the old image under the same tag. Run `minikube image rm` before `minikube image load`, then restart the Deployment. |

---

## Security notes

- The database URI and JWT secret are kept in a Kubernetes Secret and are never committed. Only the template `00-config.example.yaml` is in the repository.
- Passwords are stored as bcrypt hashes. Tokens are signed with the JWT secret and expire after 24 hours.
- Roles are enforced at the API Gateway. Internal routes (`/paymentprocess`, `/sendnotification`) are blocked there.
- Payment is simulated and returns Success or Failure at random.
- The `/logs` route is public and read-only, and the log lines contain user emails. It is meant for the class demo. In production it should sit behind the gateway with authentication.
- Public registration accepts a `role` field to simplify testing. In production, admins would be created directly in the database.
- An `emptyDir`-style or single-node volume is enough for Minikube. A multi-node cluster would need a storage class that supports shared access (ReadWriteMany).

---

## License

Course project, for educational use.