# Node.js CI/CD Pipeline

This project demonstrates a CI/CD pipeline for a Node.js application using GitHub Actions, including testing, artifact management, and deployment to a self-hosted runner.

## Features

- Automated testing on push and pull requests
- Test results captured and stored as artifacts
- Deployment to self-hosted runner
- PM2 process management for production

## Pipeline Overview

1. **Test Job**: Runs on GitHub-hosted Ubuntu runner
   - Checks out code
   - Sets up Node.js environment
   - Installs dependencies
   - Runs tests with Jest
   - Uploads test results as artifact

2. **Deploy Job**: Runs on self-hosted runner (after test job completes)
   - Downloads test results artifact
   - Displays test results
   - Sets up Node.js environment
   - Installs dependencies
   - Deploys application using PM2

## Setup Instructions

### Prerequisites
- GitHub account
- Server/machine for self-hosted runner
- Node.js installed on runner machine
- PM2 installed on runner machine (`npm install -g pm2`)

### Repository Setup
1. Clone the original repository
2. Create a new repository on your GitHub account
3. Add your repository as remote origin
4. Push the code to your repository

### Self-Hosted Runner Setup
1. Go to Repository Settings → Actions → Runners
2. Click "New self-hosted runner"
3. Follow the instructions to configure the runner on your server
4. Add a label (e.g., "self-hosted") to your runner

### Workflow Configuration
The workflow file (`.github/workflows/ci-cd.yml`) is already configured to:
- Run on push to main branch and pull requests
- Use the self-hosted runner with the label "self-hosted"
- Deploy using PM2 process manager

## Testing
The application uses Jest for testing. Tests are located in the `__tests__` directory.

Run tests locally:
```bash
npm test

## Prerequisites

- Node Version 22


### 1. For Run This Applications
```bash
# install packages
npm install 

# Testing The Applications
npm run check

# For Run the application
npm start
```


### Deployment Process
1. **Cleanup**: Removes existing process if running
   ```bash
   pm2 delete node-app || true
   ```

2. **Start Application**: Launches with absolute path
   ```bash
   pm2 start "./src/server.js" --name node-app
   ```

3. **Save Process List**: Persists PM2 configuration
   ```bash
   pm2 save
   ```

### About The Applications
1. **Route**: This Application has 2 route
   ```bash
   / # this will show a hello world page
   ```
      ```bash
   /api # this will response a json
   ```

2. **Default Port**: By Default this application will run on port 3000



