# Docker_Assignment
API/Frontend with Dockerization

# Sum Calculator (Frontend with Docker)
I have built a simple web app where we can enter two numbers and calculate their sum.  
The app is built using **HTML, CSS, and JavaScript**, and served via **nginx** inside a Docker container.

---


## How to Run

```
docker pull lokeshbnr/sum-frontend:1.1
```
```
docker run -d -p 8080:80 lokeshbnr/sum-frontend:1.1
```
