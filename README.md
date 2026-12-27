# Automated CI/CD Pipeline Using Git, GitHub, Jenkins and Apache

## Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline using Git, GitHub, Jenkins, and Apache Web Server on an AWS EC2 Ubuntu instance.

Whenever a developer pushes changes to the GitHub repository, a GitHub Webhook automatically triggers the Jenkins pipeline. Jenkins fetches the latest source code, validates website files, deploys them to Apache, and verifies the deployment.

## Architecture

Developer → Git → GitHub → GitHub Webhook → Jenkins Pipeline → Apache Web Server → Live Website

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu | Operating system |
| Git | Version control |
| GitHub | Source code repository |
| Jenkins | CI/CD automation |
| Apache | Web server |
| HTML | Website structure |
| CSS | Website styling |
| Shell scripting | Deployment and validation |

## Project Structure

```text
Git-with-Jenkins/
├── index.html
├── style.css
├── Jenkinsfile
└── README.md
```

## Jenkins Pipeline Stages

1. **Checkout:** Retrieves source code from GitHub.
2. **Build:** Validates the presence of index.html and style.css.
3. **Deploy to Apache:** Copies website files to `/var/www/html/`.
4. **Verify Deployment:** Uses curl to verify that Apache serves the website successfully.

## GitHub Webhook Integration

Configured a GitHub Webhook to notify Jenkins whenever changes are pushed to the main branch.

Webhook endpoint:

`http://YOUR_EC2_PUBLIC_IP:8080/github-webhook/`

Jenkins is configured with the GitHub hook trigger for GITScm polling option.

## Deployment Workflow

1. Modify website source code.
2. Stage and commit changes using Git.
3. Push changes to the GitHub main branch.
4. GitHub sends a webhook notification to Jenkins.
5. Jenkins automatically starts the pipeline.
6. Jenkins deploys updated files to Apache.
7. Verify the website in a browser.

## Verification

- Jenkins pipeline executed successfully.
- GitHub webhook delivery was received.
- Jenkins detected the latest Git commit.
- Apache served the updated website.
- Automatic deployment was tested after a Git push.

## Key Learning Outcomes

- Git and GitHub version control.
- Jenkins Declarative Pipeline.
- CI/CD pipeline implementation.
- GitHub Webhook integration.
- Linux server administration.
- Apache Web Server configuration.
- Automated deployment on AWS EC2.
## Project Screenshots

### 1. Live Website on Apache
![Live Website](screenshots/website-deployment.webp)

### 2. Jenkins Pipeline Execution
![Jenkins Pipeline](screenshots/pipeline-stages.webp)

### 3. GitHub Webhook Integration
![GitHub Webhook Log](screenshots/github-webhook-log.webp)

### 4. Jenkins Build History
![Jenkins Build History](screenshots/jenkins-build-history.webp)

## Author

**Nidhi Jadhav**

GitHub: [nidhijadhav708](https://github.com/nidhijadhav708)
