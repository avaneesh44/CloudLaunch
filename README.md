# CloudLaunch

CloudLaunch is a hands-on DevOps project focused on deploying a static website on AWS EC2 using Docker, Nginx and a Jenkins CI/CD pipeline.

## Project Status

In progress — the static website has been created and tested using a local Python HTTP server. Cloud deployment and CI/CD setup are planned next.

## Tools and Technologies

| Category | Tools / Technologies |
| --- | --- |
| Cloud | AWS EC2 |
| CI/CD | Jenkins |
| Containerization | Docker |
| Web Server | Nginx |
| Operating System | Ubuntu / Linux |
| Networking | SSH, HTTP |
| Version Control | Git, GitHub |
| Web Development | HTML, CSS, JavaScript |
| Runtime | Java JDK (for Jenkins) |

## Planned Architecture

```text
Developer -> GitHub -> Jenkins -> Docker -> Nginx -> Web Browser
                      |_________________________|
                                 AWS EC2 (Ubuntu)
```

Jenkins and Docker will run on an Ubuntu EC2 instance, with Nginx serving the website inside a Docker container.

## Project Structure

```text
CloudLaunch/
├── index.html      # Website structure
├── style.css       # Website styling
├── script.js       # Website functionality
└── README.md       # Project documentation
```

A `Dockerfile` and `Jenkinsfile` will be added during deployment and automation.

## Run Locally

Prerequisites: Python 3 and a web browser.

Open a terminal in the project directory and run:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://localhost:8000> in your browser. The HTML, CSS and JavaScript files should load successfully. Use the website's status button to test its functionality.

Press `Ctrl+C` in the terminal to stop the server.

## Planned CI/CD Pipeline

| Stage | Description |
| --- | --- |
| Build | Build a Docker image containing the static website and Nginx. |
| Deploy | Run or replace the website container on AWS EC2. |
| Verify | Send an HTTP request and confirm the deployed website responds successfully. |

## Planned Network Configuration

| Port | Service | Access |
| --- | --- | --- |
| 22 | SSH | Trusted administrator IP only |
| 80 | HTTP / Nginx | Public website access |
| 8080 | Jenkins | Local access via SSH tunnel; no public inbound rule required |
| 8000 | Python HTTP server | Local development only |

## Project Roadmap

- [x] Create the static website using HTML, CSS and JavaScript.
- [x] Start a local HTTP server and verify website files return HTTP 200.
- [ ] Push the source code to GitHub.
- [ ] Provision an AWS EC2 Ubuntu instance and configure security groups.
- [ ] Connect to the EC2 instance using SSH.
- [ ] Install Docker and deploy the website using Nginx.
- [ ] Install Java and Jenkins.
- [ ] Create a three-stage Jenkins CI/CD pipeline.
- [ ] Configure automated deployment and verify the website.

## Learning Objectives

- Cloud infrastructure provisioning and Linux administration
- Docker image building and container deployment
- Web hosting with Nginx
- CI/CD automation using Jenkins
- Network access control and HTTP-based deployment verification

## Author

Avaneesh
