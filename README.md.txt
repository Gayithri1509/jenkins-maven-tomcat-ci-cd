# Automatic Website Deployment (CI/CD) with Jenkins, Maven and Tomcat on AWS

A DevOps project where a website is **built and published automatically** every time I run a Jenkins job. I set up the servers, tools and the full pipeline myself.

## Overview
**Topics I learned and how they connect**
![DevOps learning map](screenshots/0-devops-learning-map.png)

**Pipeline used in this project**
![Project pipeline](screenshots/0b-project-pipeline.png)

## What this project does
1. Code is taken from GitHub.
2. Jenkins builds it using Maven and creates a `.war` file.
3. Jenkins sends the `.war` file to a Tomcat server.
4. The website goes live without any manual copying.

## Tools used
| Tool | Why I used it |
|------|---------------|
| AWS EC2 (Ubuntu) | Two cloud servers: one for Jenkins, one for Tomcat |
| Java 25 | Needed to run Jenkins, Maven and Tomcat |
| Maven 3.9 | Builds the project into a `.war` file |
| Jenkins 2.580 | Runs the build and deployment automatically |
| Apache Tomcat 11 | Hosts the website |
| MobaXterm | Connects to the servers over SSH |
| Git / GitHub | Stores the source code |

## Project files
```
├── pom.xml          Maven settings (tells Maven what to build)
├── Dockerfile       Container setup file (not used in this pipeline)
└── src/main/
    ├── java/com/demo/MavenDemoApplication.java   Application code
    ├── resources/static/                         Web page (index.html, style.css)
    └── webapp/                                   Web application folder
```

## Steps I followed
1. Created two Ubuntu servers on AWS EC2.
2. Connected to both servers using MobaXterm (SSH).
3. **Jenkins server:** installed Java, Maven and Jenkins.
4. **Web server:** downloaded Apache Tomcat and started it (`sh startup.sh`).
5. Opened Jenkins in the browser and created a Freestyle job named `maven proj`.
6. Connected the job to the GitHub repository and added the Maven build step.
7. Added the post-build step *Deploy war/ear to a container* with the Tomcat server details.
8. Ran the job. Result: **BUILD SUCCESS** and **Finished: SUCCESS**.
9. Opened the website in the browser at `http://<tomcat-server-ip>:8080/maven-demo-1.0/`.

## Screenshots (from my own servers)
**Tomcat started on the web server**
![Tomcat started](screenshots/1-tomcat-started.jpg)

**Java and Maven installed on the Jenkins server**
![Maven setup](screenshots/3-maven-java-setup.jpg)

**Jenkins build and deployment successful**
![Jenkins success](screenshots/2-jenkins-build-success.jpg)

**Tomcat Manager showing the deployed app `maven-demo-1.0`**
![Tomcat manager](screenshots/4-tomcat-manager.jpg)

**Live website**
![Live website](screenshots/5-live-website.jpg)

## My role in this project
Although this is a simple demo application, I set up and ran the **whole pipeline myself**: cloud servers, software installation, the Jenkins job, the Maven build and the deployment to Tomcat. I understand every step of how the code goes from GitHub to a live website.

The same flow (get code, build, test, deploy) is used in bigger projects too. Larger projects add more steps, but the way of working stays the same, so a demo project gives me the same understanding.

## What I learned
I learned these topics in my DevOps course:

1. **AWS & Virtual Machines:** creating an AWS account, launching Ubuntu servers (EC2), and connecting to them using SSH.
2. **Linux:** everyday commands, moving around and managing files and folders, managing processes (including daemon and zombie processes), and the `awk`, `curl` and `ping` commands.
3. **Shell Scripting:** writing scripts with functions and command substitution to automate tasks.
4. **Git & GitHub:** how Git works inside, the daily workflow, `git diff`, `git restore`, `git reset`, branches, and working with GitHub repositories.
5. **Ansible:** how server setup can be automated, running Ansible commands, and installing Nginx using Ansible.
6. **Docker:** containers, building images, and pushing and pulling images with Docker Hub.
7. **Maven:** how Maven builds a project and creates a `.war` file.
8. **Jenkins:** installing Jenkins, plugins, master and slave nodes, Freestyle projects, declarative pipelines and build triggers.
9. **CI/CD:** putting it all together in a project: build, test and deploy automatically.

**What this project taught me**
- How to set up servers on AWS and connect to them.
- How Maven turns code into a deployable `.war` file.
- How Jenkins automates the build and deployment.
- How a web application runs on Tomcat.
