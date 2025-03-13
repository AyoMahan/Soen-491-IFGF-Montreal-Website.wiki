## Overview
Continuous Integration (CI) and Continuous Deployment (CD) pipeline for the IFGF Montreal website project is managed using GitHub Actions and integrates Docker Hub for containerized deployment.

The pipeline consists of two main stages:

Continuous Integration (CI)

Runs when code is pushed to main or a pull request is created.
Installs dependencies and runs tests.
Lints and builds the Vue app.
Continuous Deployment (CD)

Runs after a successful CI stage.
Builds a Docker image and pushes it to Docker Hub.
Can be extended to deploy the container to a cloud provider.
The workflow uses GitHub Secrets for sensitive credentials.

## Process

1. Developer pushes code to the main branch.

2. GitHub Actions runs the CI pipeline:

Installs dependencies
Runs tests and linting
Builds the Vue app

3. If CI succeeds, the CD pipeline:

Logs into Docker Hub
Builds the Docker image
Pushes the image to Docker Hub

4. The image is now ready for deployment to a hosted server(for future iterations)


![image](https://github.com/user-attachments/assets/63088e0a-9d99-407c-b832-71b950a7640b)

![image](https://github.com/user-attachments/assets/c8658c7b-d172-41c5-a38b-271a8ef6fe07)

![image](https://github.com/user-attachments/assets/c02cac3b-f1ae-4e45-96e6-273ffc436c0e)


