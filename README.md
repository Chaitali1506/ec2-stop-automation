☁️ AWS EC2 Stop Automation
<p align="center">
  <img src="AWS-EC2-Stop-Automation-Pipeline.png" alt="AWS EC2 Stop Automation using Python Boto3 and Jenkins" width="100%">
</p><h3 align="center">

Automating AWS EC2 Instance Shutdown using Python, Boto3 & Jenkins</h3>📌 Project Overview
This project automates the shutdown of selected AWS EC2 instances using Python, Boto3, and Jenkins.

The Python script connects to AWS in the ap-south-1 region, identifies EC2 instances that are currently running and have the tag AutoStop=true, and stops the matching instances. Jenkins runs the script as part of a pipeline using AWS credentials stored securely in Jenkins Credentials.

The goal is to reduce unnecessary compute usage by automating the stopping of instances that have been explicitly marked for shutdown.
🎯 Project Objectives
- ☁️ Automate EC2 instance shutdown.
- 🏷️ Select instances using the AutoStop=true tag.
- 🐍 Use Python and Boto3 to interact with AWS services.
- 🔐 Access AWS through credentials managed by Jenkins.
- ⚙️ Execute the automation through a Jenkins pipeline.
- 📋 Display execution results and pipeline status.
🛠️ Technologies Used
Technology	Purpose
☁️ AWS EC2	Virtual machine instances to manage
🐍 Python	Automation scripting
🔗 Boto3	AWS SDK for Python
🔧 Jenkins	Pipeline orchestration
📂 Git	Version control
🐙 GitHub	Source code hosting
🐧 Linux	Execution environment


⚙️ How It Works
1. The Jenkins pipeline starts and cleans the workspace.
2. Jenkins checks out the repository source code.
3. Jenkins makes AWS credentials available to the pipeline through its Credentials configuration.
4. The pipeline executes stop_ec2.py using the configured Python virtual environment.
5. Boto3 connects to EC2 in ap-south-1.
6. The script searches for instances in the running state with the tag AutoStop=true.
7. If matching instances are found, the script requests AWS to stop them. Otherwise, it prints that no matching running instances were found.
8. Jenkins reports the pipeline result.
🔄 Automation Workflow
```mermaid
flowchart TD
    A[GitHub Repository] --> B[Jenkins Pipeline]
    B --> C[Clean Workspace]
    C --> D[Checkout Source Code]
    D --> E[Load AWS Credentials]
    E --> F[Run stop_ec2.py]
    F --> G[Boto3 EC2 Client - ap-south-1]
    G --> H[Find Running Instances]
    H --> I{AutoStop=true?}
    I -- Yes --> J[Stop Matching EC2 Instances]
    I -- No --> K[Print No Matching Instances]
    J --> L[Report Pipeline Status]
    K --> L
```
🏷️ EC2 Tag Configuration
The script only selects instances matching both filters:
Filter	Required value
Instance state	running
Tag key	AutoStop
Tag value	true
AWS region	ap-south-1


Before running the pipeline, add the tag below to each EC2 instance that you intend to stop:
Key:   AutoStop
Value: true
⚠️ Important: Any running instance in the configured region that matches this tag can be stopped by the script. Do not apply this tag to production or critical instances unless shutdown is intended. Stopping an instance can interrupt workloads and may affect temporary storage and public IP behavior.
📁 Project Structure
ec2-stop-automation/
│
├── Jenkinsfile
├── stop_ec2.py
├── AWS-EC2-Stop-Automation-Pipeline.png
└── README.md
💻 Run the Script Locally
1️⃣ Clone the repository
git clone https://github.com/Chaitali1506/ec2-stop-automation.git
cd ec2-stop-automation
2️⃣ Create and activate a virtual environment
python3 -m venv ec2-venv
source ec2-venv/bin/activate
3️⃣ Install Boto3
pip install boto3
4️⃣ Configure AWS credentials
Configure credentials using an approved AWS method, such as an IAM role or a local AWS CLI profile. Do not hardcode access keys in the Python script or commit them to GitHub.
5️⃣ Run the script
python stop_ec2.py
🔧 Jenkins Pipeline Configuration
The repository's Jenkinsfile includes these stages:
- 🧹 Clean Workspace: Removes files from the previous workspace.
- 📥 Checkout: Retrieves source code from the configured SCM.
- 🛑 Stop EC2 Instances: Binds the Jenkins AWS credential with ID awscreds and runs:
~/ec2-venv/bin/python stop_ec2.py
- 📋 Post Actions: Prints a success or failure message and confirms pipeline completion.
Jenkins Prerequisites
1. Install Jenkins and the required Pipeline and Workspace Cleanup plugins.
2. Ensure the Jenkins agent has Python 3, Git, and the required virtual environment with Boto3 installed.
3. Configure an AWS credential in Jenkins with the ID awscreds, matching the credential binding used in the Jenkinsfile.
4. Ensure the AWS identity has only the required EC2 permissions, including describing instances and stopping the intended instances.
5. Configure the pipeline job to use this GitHub repository and its Jenkinsfile.
🔐 Security recommendation: Prefer an IAM role attached to the Jenkins EC2 instance or another short-lived credential mechanism where possible. Never expose AWS access keys in source code, console output, or screenshots. Restrict ec2:StopInstances permissions to the intended resources where practical.
📊 Example Console Output
When matching instances are found, the script prints their instance IDs and requests that AWS stop them:
Running instances found:
i-xxxxxxxxxxxxxxxxx

Stopping instances...
All running EC2 instances have been stopped.
If no matching running instances are found:
No running EC2 instances found.
The exact output depends on the EC2 instances and tags in your AWS account.
📚 Key Learnings
- Connecting Python applications to AWS using Boto3.
- Using EC2 describe_instances filters.
- Managing EC2 instances programmatically.
- Using tags to target cloud resources.
- Integrating AWS credentials with Jenkins.
- Executing Python automation through a Jenkins pipeline.
- Applying basic cloud cost-optimization practices.
🔮 Future Enhancements
- ⏰ Add a configurable Jenkins schedule for automatic execution.
- 🧪 Add a dry-run mode to preview selected instances before stopping them.
- 📧 Add email or chat notifications after pipeline execution.
- 📄 Add structured logs and error handling.
- 🛡️ Add stricter resource filters and approval before stopping critical instances.
👩‍💻 Author
Chaitali Kale

Aspiring DevOps Engineer

🔗 GitHub Profile

🔗 Project Repository
⭐ If you find this project useful, feel free to explore the repository and share your feedback!

#AWS #EC2 #Python #Boto3 #Jenkins #DevOps #CloudAutomation #CostOptimization
