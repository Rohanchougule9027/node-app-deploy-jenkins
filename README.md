# 🚀Complete Guide: Node.js Deployment on Jenkins Using Freestyle Project
Automating your Node.js application deployment with Jenkins helps you deliver updates quickly, reliably, and consistently. This tutorial will walk you through setting up Jenkins freestyle projects to pull your code from GitHub, install dependencies, and deploy your Node.js app using pm2.

## Architecture Diagram

![](./freestyle%20project%20img/architecture.jpg)

* Jenkins running the pipeline jobs. The GitHub repo hosts your Node.js application code.             
* pm2 ensures your app runs continuously and restarts on failure.   
* The application is accessible externally on port 3000.
---
## Prerequisites
Before you start, make sure you have the following in place:                          
* A Linux server (Ubuntu/Debian recommended) with Jenkins installed and running. Jenkins runs as a dedicated user (jenkins).              
* Jenkins user has sudo privileges so it can install software and manage processes.
* Git plugin installed in Jenkins.
* Node.js application source code hosted on a Git repository (e.g., GitHub).
* Open Jenkins web UI port (default 8080) accessible via your security groups.
* Open your Node.js application port (e.g., 3000) in security group to allow external access.
---
## Setting Up Jenkins Freestyle Project
We will create four Jenkins freestyle jobs to automate the deployment pipeline:
* Job-1: setup-env: install node, npm and pm2(globally)
* job-2: node-pull-repo: Pull latest source code from Git.
* job-3: node-install-deps: Install Node.js dependencies (npm install).
* job-4: node-deploy-app: Deploy/start the Node.js application using PM2.
---
## Job-1: setup environment
* Click New Item.   
* Enter name: setup-env.  
* Choose Freestyle project, click OK.

 ### Bulid Steps > Execute shell:
 sudo apt install nodejs -y   
sudo apt install npm -y   
sudo npm install -g pm2

 ![](./freestyle%20project%20img/setup-env.jpg)

**Add Post-bulid Action > Bulid other project**

* Enter downstream job's name: node-pull-repo        
* Then click save
---
## Job-2: Pull repo from github
* Click New Item.
* Enter name: node-pull-repo.
* Choose Freestyle project, click OK.
* Scroll to Source Code Management, select Git.
* Enter your Git repository URL, e.g.: https://github.com/iamtruptimane/node-js-app-CICD.git
* Branch: main(or whatever your default is)

![](./freestyle%20project%20img/node-pull.jpg)

**Add Post-bulid Action > Bulid other project**
* Enter downstream job's name: node-pull
* Then click save
---
## Job-3: Install Dependencies
* Click New Item.
* Enter name: node-install-deps.
* Choose Freestyle project, click OK.
* Bulid Steps > Execute shell:   
`cd /var/lib/jenkins/workspace/node-pull-repo
sudo npm install`

![](./freestyle%20project%20img/install-depen.jpg)

**Add Post-bulid Action > Bulid other project**
* Enter downstream job's name: install-dependency
* Then click save
---
## Job-4: Install Dependencies
* Click New Item.
* Enter name: node-deploy-app.
* Choose Freestyle project, click OK.
* Bulid Steps > Execute shell:  
`cd /var/lib/jenkins/workspace/node-pull-repo
pm2 start app.js --name node-app || pm2 restart node-app`

![](./freestyle%20project%20img/deploye.jpg)

**Add Post-bulid Action > Bulid other project**
* Enter downstream job's name: deploy-node
* Then click save
---
## Running the Pipeline
1. Go to Jenkins dashboard.  
2. Click on setup-env.
3. Click Build Now.
4. This will trigger the downstream jobs in order.    
* setup-env (install node, npm and pm2)
* then node-pull(pull code),
* then install-dependencies(install dependencies),
* then deploy-node-app(deploy app).
---
**Access Application**   
open browser and go to   
`http://<Public-IP>:3000`

![](./freestyle%20project%20img/susfull.jpg)

---
## Conclusion
By setting up Node.js deployment on Jenkins using freestyle projects, you’ve built a simple yet effective Freestyle pipeline that automates pulling code from a repository, installing dependencies, and deploying the application with pm2.

This approach not only saves time but also reduces human errors, ensuring your application is always up-to-date and running smoothly. While freestyle projects are great for getting started, you can later upgrade to Jenkins Pipeline as Code for more flexibility, scalability, and better maintainability.

With the right automation in place, you can focus more on building features and less on managing deployments — turning ideas into running applications faster than ever!









