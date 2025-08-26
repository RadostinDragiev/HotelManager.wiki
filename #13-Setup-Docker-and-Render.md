# Deployment Story: DockerHub & Render Integration

This document outlines the steps to create a DockerHub image, set up continuous integration (CI), and deploy it to Render.

---

## 1. DockerHub

### Objectives
- Create a DockerHub image with appropriate tags.
- Add CI for updating the image on every push to `main`.

### Steps
1. **Create DockerHub Repository**
   - Go to [DockerHub](https://hub.docker.com/) and create a new repository.
   - Choose a meaningful name and description.

2. **Dockerfile**
   - Ensure your project has a `Dockerfile` configured properly.
   - Example:
     ```dockerfile
     FROM node:18
     WORKDIR /app
     COPY package*.json ./
     RUN npm install
     COPY . .
     CMD ["npm", "start"]
     ```

3. **Tagging the Image**
   - Use semantic versioning or `latest` for tags:
     ```bash
     docker build -t username/repository:latest .
     docker tag username/repository:1.0.0 username/repository:latest
     ```

4. **Continuous Integration (CI)**
   - Add a CI workflow (e.g., GitHub Actions) to build and push the image on every push to `main`.
   - Example GitHub Action:
     ```yaml
     name: Docker Build & Push
     on:
       push:
         branches:
           - main
     jobs:
       build-and-push:
         runs-on: ubuntu-latest
         steps:
           - uses: actions/checkout@v3
           - name: Log in to DockerHub
             uses: docker/login-action@v2
             with:
               username: ${{ secrets.DOCKER_USERNAME }}
               password: ${{ secrets.DOCKER_PASSWORD }}
           - name: Build and Push
             run: |
               docker build -t username/repository:latest .
               docker push username/repository:latest
     ```

---

## 2. Render

### Objectives
- Setup a Render project.
- Link it to the DockerHub image.
- Add CI for redeploying the newest version from DockerHub.

### Steps
1. **Create a Render Project**
   - Go to [Render](https://render.com/) and create a new Web Service.
   - Select **Docker** as the environment.

2. **Connect DockerHub**
   - Link your DockerHub repository.
   - Choose the tag you want Render to deploy (e.g., `latest`).

3. **Continuous Deployment**
   - Enable automatic deploys on new image pushes from DockerHub.
   - Optionally, configure Render’s webhook to trigger redeploy on every DockerHub update.

---

## ✅ Summary

- DockerHub image is built and updated automatically on `main` pushes.
- Render is linked to DockerHub and redeploys automatically with the latest image.
- CI/CD pipelines ensure smooth deployment from code → Docker → Render.

