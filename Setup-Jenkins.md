### Step 1: Configure Jenkins on VPS

#### 1. **Install Jenkins**
   - Update system packages and install Jenkins:
     ```bash
     sudo apt update
     sudo apt install openjdk-11-jdk -y
     wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
     sudo sh -c 'echo deb http://pkg.jenkins.io/debian binary/ > /etc/apt/sources.list.d/jenkins.list'
     sudo apt update
     sudo apt install jenkins -y
     ```
   - Start and enable Jenkins:
     ```bash
     sudo systemctl start jenkins
     sudo systemctl enable jenkins
     ```

   - Access Jenkins via `http://<VPS_IP>:8080` and complete the setup.

#### 2. **Install Required Plugins**
   - Go to Jenkins Dashboard → Manage Jenkins → Plugins.
   - Install:
     - Docker
     - Git
     - SonarQube Scanner
     - Trivy
     - OWASP Dependency-Check
     - Pipeline

### Step 2: Configure Docker in Jenkins

#### 1. Install Docker Plugin:
   - In Jenkins, install the Docker Pipeline plugin.

#### 2. Enable Jenkins User for Docker:
   ```bash
   sudo usermod -aG docker jenkins
   sudo systemctl restart jenkins
   ```

### Step 3: Configure Pipeline

#### 1. Create a Pipeline Job:
   - Create a new Jenkins pipeline job.
   - Add your GitHub repository URL under "Source Code Management".

#### 2. Write `Jenkinsfile`:
   Place the following `Jenkinsfile` in your repository's root:
   ```groovy
   pipeline {
       agent any
       stages {
           stage('Checkout') {
               steps {
                   checkout scm
               }
           }
           stage('Run Security Tests') {
               parallel {
                   stage('SonarQube Analysis') {
                       steps {
                           withSonarQubeEnv('SonarQubeServer') {
                               sh './gradlew sonarqube'
                           }
                       }
                   }
                   stage('Trivy Scan') {
                       steps {
                           sh 'trivy image my-portfolio:latest'
                       }
                   }
                   stage('OWASP Dependency Check') {
                       steps {
                           sh './dependency-check.sh'
                       }
                   }
               }
           }
           stage('Build Docker Image') {
               steps {
                   sh 'docker build -t my-portfolio:latest .'
               }
           }
           stage('Deploy to VPS') {
               steps {
                   sh '''
                   docker stop portfolio || true
                   docker rm portfolio || true
                   docker run -d --name portfolio -p 80:80 my-portfolio:latest
                   '''
               }
           }
       }
   }
   ```
### Step 4: Reverse Proxy with Nginx
#### 1. Configure Nginx
   - Create an Nginx configuration file:
     ```bash
     sudo nano /etc/nginx/sites-available/portfolio
     ```
     Add the following content:
     
   ```nginx
   server {
       listen 80;
       server_name jenkins.yourdomain.com;

       location / {
           proxy_pass http://127.0.0.1:8080;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       }
   }

   server {
       listen 80;
       server_name yourdomain.com;

       location / {
           proxy_pass http://127.0.0.1:8081;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       }
   }
   ```
   - Enable the site and restart Nginx:
     ```bash
     sudo ln -s /etc/nginx/sites-available/portfolio /etc/nginx/sites-enabled/
     sudo nginx -t
     sudo systemctl restart nginx
     ```
### Step 5: Testing
   - Push changes to your GitHub repository and verify Jenkins triggers the pipeline.
   - Ensure all tests pass and the project deploys successfully. 