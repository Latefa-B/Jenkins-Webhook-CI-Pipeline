# Step-by-step Guide to Automating Builds with Webhooks and Pipelines using Jenkins
Jenkins is one of the most widely used and powerful tools in the DevOps world for implementing Continuous Integration (CI) and Continuous Delivery (CD) pipelines. As an open-source automation server, it enables teams to build, test, and deploy software efficiently through automated workflows. Highly extensible by design, Jenkins supports a vast range of plugins that integrate seamlessly with various tools and technologies. It serves as a centralized automation platform that orchestrates and streamlines repetitive tasks involved in software development, such as : Building software (compiling code), Testing software (running automated tests), Deploying software (sending it to servers or Kubernetes clusters) and Monitoring the execution of these tasks. Enhancing productivity, consistency, and delivery speed.
Previously, we learned how to manually trigger our Jenkins jobs. While this works for testing, a core principle of Continuous Integration (CI) is automation: builds should be triggered automatically whenever a developer pushes new code. This is achieved using webhooks. A webhook is a mechanism where your Git repository (e.g., GitHub) sends an automatic notification to Jenkins whenever a specific event occurs (like a code push).
Beyond automation, professional CI/CD pipelines use Jenkins Pipelines. A Jenkins Pipeline is a suite of plugins that supports implementing and integrating continuous delivery pipelines into Jenkins. It defines your entire CI/CD process as code, stored in a file called Jenkinsfile in your SCM. This offers significant advantages over Freestyle projects, such as version control, reusability, and better visualization of complex workflows.

This comprehensive step-by-step guide walks you through the process of Automating Builds with Webhooks and Pipelines using Jenkins. In this project, you will set up a GitHub webhook to automatically trigger a Jenkins build, and you'll create your first Jenkins Pipeline job using a Jenkinsfile. The aim of this project is to learn : 
How to configure GitHub webhooks to automatically trigger Jenkins builds.
- The difference between Freestyle projects and Jenkins Pipelines.
- How to define a simple Declarative Pipeline in a Jenkinsfile.
- How to integrate a Jenkinsfile with a Jenkins job.
- How to observe pipeline execution in Jenkins's Stage View.

## Prerequisites
- Jenkins server is running with Docker access: -v /var/run/docker.sock:/var/run/docker.sock
- You have Docker Hub credentials created in Jenkins.
- You have a GitHub account.

### Step 1: Prepare Your Application with a Jenkinsfile
The Jenkinsfile is the heart of a Jenkins Pipeline. It's a text file that defines your CI/CD pipeline's stages and steps using Groovy syntax. It lives in the root of your Git repository, making your pipeline version-controlled alongside your application code. To complete Step 1, follow the instructions below : 
- Navigate to your jenkins-git-app folder and make sure your working directory has the required files : app.py, requirements.txt and Dockerfile.
<img width="705" height="61" alt="1" src="https://github.com/user-attachments/assets/30f21c80-484e-411f-bfd0-7c10d698c6d0" />

- Create a new file in your jenkins-git-app folder named Jenkinsfile (no file extension).
- Open Jenkinsfile and paste the following content:
<img width="1203" height="874" alt="2" src="https://github.com/user-attachments/assets/8c9839b4-c754-4346-849b-fc591a5ccdc1" />
<img width="572" height="185" alt="3" src="https://github.com/user-attachments/assets/aea57b6d-c843-4375-8a2a-262c5debb948" />

**IMPORTANT**: Replace YOUR_DOCKERHUB_USERNAME with your actual Docker Hub username in the Jenkinsfile.
Save Jenkinsfile.


- Commit and push the new Jenkinsfile to your GitHub repository: 
- cd jenkins-git-app 
- git add Jenkinsfile 
- git commit -m "Add Jenkinsfile for pipeline" 
- git push <your-branch-name>
<img width="773" height="270" alt="4" src="https://github.com/user-attachments/assets/d8f2d293-1691-4dcf-9836-f6d4510dada9" />

### Step 2: Configure Jenkins for Webhooks
For GitHub to notify Jenkins about new commits, you need to configure a webhook. Jenkins needs to know how to receive these notifications, and GitHub needs to know where to send them. To complete Step 2, follow the instructions below : 
- Go to Jenkins → Manage Jenkins → Manage Plugins
<img width="1451" height="635" alt="6" src="https://github.com/user-attachments/assets/c47c0468-1a1e-4516-bf52-06fa04afd1ed" />

- Search for : GitHub Integration Plugin
<img width="1452" height="350" alt="7" src="https://github.com/user-attachments/assets/b93b5c34-ae6a-4e70-b09e-1c5637435622" />

- Install (or ensure it’s installed).
- Save.
<img width="1450" height="612" alt="8" src="https://github.com/user-attachments/assets/77e40705-5400-4e53-8586-0a8477e3ec86" />


### Step 3: Create a Jenkins Pipeline Job
Instead of a Freestyle project, we'll create a "Pipeline" job. To complete Step 3, follow the instructions below : 
- From the Jenkins Dashboard, click "New Item."
- In the "Enter an item name" field, type Python-Docker-Pipeline.
- Select "Pipeline" and click "OK."
<img width="1404" height="828" alt="9" src="https://github.com/user-attachments/assets/8ea9916e-dc6b-4ca6-b5e7-6e7ba672952f" />

- You will be taken to the project configuration page.
- General section: In the "Description" field, type: CI/CD Pipeline for Python Docker app from Jenkinsfile.
<img width="1443" height="310" alt="10" src="https://github.com/user-attachments/assets/b2baaff2-89bf-4822-8747-266d52586ef5" />

- Build Triggers section: Check "GitHub hook trigger for GITScm polling." This enables Jenkins to listen for webhooks from GitHub.
<img width="1442" height="464" alt="11" src="https://github.com/user-attachments/assets/e345267a-bd54-4f1a-ab82-287d1b6a981f" />


- Pipeline section (at the bottom):
- Select "Definition:" Pipeline script from SCM.
- SCM: Select "Git."
- Repository URL: https://github.com/YOUR_GITHUB_USERNAME/jenkins-python-app.git (replace with your repo).
- Credentials: (If private repo, select your GitHub credentials).
<img width="1436" height="765" alt="12" src="https://github.com/user-attachments/assets/1c61c80f-0b14-48b1-bdc2-3732e3d14e52" />
<img width="1440" height="719" alt="13" src="https://github.com/user-attachments/assets/23e8dd61-3f76-4b7c-b133-aeccaa0b8da5" />

- Branches to build: /your-branch-name.
- Script Path: Jenkinsfile (This is the default, and it should match the name of the file you created in Step 1).
- Click "Save."
<img width="1444" height="625" alt="14" src="https://github.com/user-attachments/assets/a7e86c00-b2e3-41bf-8cc5-180484fea5fc" />

### Step 4: Configure Webhook in GitHub
Now that Jenkins is ready to receive webhooks, you need to tell GitHub where to send them. To complete Step 4, follow the instructions below : 
- Open your web browser and go to your GitHub repository(https://github.com/YOUR_GITHUB_USERNAME/jenkins-python-app).
- Click on "Settings" (usually near the top right).
<img width="1458" height="659" alt="15" src="https://github.com/user-attachments/assets/6c29d508-f62c-4644-bdf3-539c9fed0d67" />

- In the left sidebar, click "Webhooks."
<img width="1461" height="593" alt="16" src="https://github.com/user-attachments/assets/97f39483-0340-4dc0-a45c-f729747c88b3" />

- Click "Add webhook."
<img width="1453" height="448" alt="17" src="https://github.com/user-attachments/assets/0b85ec44-5f60-4d8a-a3f6-a725e40310d5" />

- Fill in the details: Payload URL: http://YOUR_JENKINS_IP_OR_HOSTNAME:8080/github-webhook/
<img width="1313" height="798" alt="18" src="https://github.com/user-attachments/assets/3ac7f7e0-0365-4d09-ada4-a343111dc402" />

**IMPORTANT**: If you are running Jenkins locally, you might need to use your computer's actual IP address instead of localhost for GitHub to reach it (e.g., http://192.168.1.100:8080/github-webhook/). If your local machine is behind a firewall or NAT, you might need to use a tool like ngrok to expose your local Jenkins instance to the internet for GitHub to  reach it. For simplicity in a lab, ensure your Jenkins IP is reachable from GitHub.
**Content type**: application/json
**Secret**: (Leave empty for this public lab, but in production, you'd generate a secret in Jenkins and paste it here for security). Which events would you like to trigger this webhook? Select "Just the push event."
**Active**: Ensure this is checked.

- Click "Add webhook."
**Expected output** : GitHub will try to send a test payload. You should see a green checkmark next to the webhook if it was successful. If it's red, click on it to see the error details.
<img width="1460" height="708" alt="19" src="https://github.com/user-attachments/assets/3c2b2e1e-7d9c-4e97-9067-91de1a1a81a6" />


### Step 5: Trigger the Pipeline Automatically
Make a small change to your application code, commit it, and push it to GitHub. GitHub will send a webhook, and Jenkins will automatically detect it and start a new pipeline run. To complete Step 5, follow the instructions below : 
- Navigate to your jenkins-git-app folder locally. Open app.py and make a small change (e.g., add a comment, change a print statement).
- Commit and push this change to GitHub: 
- cd jenkins-git-app
- git add app.py
- git commit -m "Trigger pipeline via webhook"
- git push <your-branch-name>
<img width="584" height="285" alt="20" src="https://github.com/user-attachments/assets/ba069da7-a5ef-4476-8340-baff59a129a7" />


- Open Jenkins → Python-Docker-Pipeline. A new build should start automatically.
- View:
- Stage View
- Console Output
<img width="1444" height="457" alt="21" src="https://github.com/user-attachments/assets/ee683759-712a-44fe-9f19-da81be1b350b" />

**Error : ERROR: script returned exit code 127. Finished: FAILURE.**
<img width="1455" height="817" alt="22" src="https://github.com/user-attachments/assets/f7667f17-f51a-4420-a397-92b1e1311964" />
<img width="1444" height="755" alt="23" src="https://github.com/user-attachments/assets/3e5d3f0b-06bf-433f-96bf-fe4faf2ef75f" />

**Explanation** : Exit code 127 refers to “command not found”. This means that Jenkins tried to run a command, and the system could not find it. To troubleshoot the error we will check if Docker is installed inside the container or not.

**Troubleshooting steps** : 

- Step 1 : Check if Docker is installed inside the Jenkins Container.
- Run the command : docker exec -it –user root jenkins-server bash
- then Run docker —version.
<img width="669" height="79" alt="24" src="https://github.com/user-attachments/assets/83883a09-b88c-438d-bd91-eced8bf6cf12" />

- Docker is not installed inside the Jenkins Container. This might be the reason why the pipeline job was failing.
- Step 2 : remove the container and run it again. Then check if Docker is properly installed.
- run the commands blow :
<img width="751" height="265" alt="25" src="https://github.com/user-attachments/assets/1713ba2d-8c2c-4f82-a91f-da11c432cb98" />

- Step 3 : Check if the build is successful and Check the output of Console output.
<img width="1452" height="647" alt="26" src="https://github.com/user-attachments/assets/7838c856-d6d3-408e-9b30-1c111311de69" />

<img width="1459" height="469" alt="28" src="https://github.com/user-attachments/assets/e2dc2f80-aee1-43b3-9acf-8cb544ddfb4a" />


- Go to Docker Hub → confirm the new image was pushed.
Congratulations! You've successfully set up an automated CI/CD pipeline in Jenkins, triggered by Git webhooks, and defined as code in a Jenkinsfile. This is a powerful and standard practice in DevOps.

### Step 6 : Clean Up (Optional but Recommended)
To clean up, delete the Jenkins job and remove the webhook from GitHub. To complete Step 6, follow the instructions below : 
- Open your web browser to the Jenkins Dashboard.
- Click on Python-Docker-Pipeline.
- In the left navigation, click "Delete Pipeline." Confirm the deletion.
- Remove the webhook from GitHub:
- Go to your GitHub repository settings -> "Webhooks."
- Find the Jenkins webhook you created and click "Delete."
<img width="1468" height="549" alt="30" src="https://github.com/user-attachments/assets/3cf930d8-d7a5-4289-b61b-f49a49c00a0a" />

- Stop and remove Jenkins Docker container and volume (if completely finished):
- docker stop jenkins-server
- docker rm jenkins-server
<img width="575" height="113" alt="29" src="https://github.com/user-attachments/assets/5e377aec-7635-4499-9190-634497bdbf6b" />


### Summary
This breakdown provides a step-by-step guide to Automating Builds with Webhooks and Pipelines using Jenkins. By completing this lab, we advanced our understanding of Jenkins by introducing automation and pipeline-as-code concepts : two cornerstones of modern CI/CD practices. By configuring GitHub webhooks, we enabled Jenkins to automatically trigger builds whenever new code was pushed, eliminating the need for manual intervention and ensuring that integration happens continuously and reliably. We also created and executed our first Jenkins Pipeline using a Jenkinsfile, defining each stage of the build process through code stored in version control. This approach not only promotes transparency and reproducibility but also allows for greater flexibility and scalability in managing complex workflows.

Overall, this project demonstrated how Jenkins, combined with webhooks and pipelines, enables a fully automated and traceable development lifecycle—enhancing collaboration, reducing integration errors, and paving the way toward continuous delivery.

