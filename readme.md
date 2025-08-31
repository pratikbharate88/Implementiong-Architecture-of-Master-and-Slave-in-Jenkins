# Implementiong Architecture of Master and Slave in Jenkins

## What is Jenkins ?

Jenkins is an open-source tool written in Java that automates software development lifecycle tasks like build, test, deploy, and more. In this article, we will discuss how to configure Jenkins master-slave setup also called master-slave or master-agent architecture.

![](./Images/jenkins-1.webp)


## Why do we need Master and Slave Architecture ?

When we build the Jenkins job in a single Jenkins master node then Jenkins uses the resource of the base machine and If no executor is available then the jobs are queued in the Jenkins server. Sometimes you might need several different environments to test your builds. A single Jenkins server cannot do this. It is recommended not to run different jobs in the same system that required a different environment. In such scenarios where we need a different machine with a different environment that takes the specific job from the master to build.

On the same Jenkins setup, multiple teams are working on their jobs. All jobs are running on the same base operating system and the base operating system has limited resources. Also, we don’t want to put our data on the same system where other teams can read it.


![](./Images/master%20and%20slave.png)



## Jenkins Distributed Architecture


Jenkins uses A Master-Slave architecture to manage distributed builds. The machine where we install Jenkins software will be Jenkins master and that runs on port 8080 by default. On the slave machine, we install a program called Agent. This agent requires JVM. This agent executes the tasks provided by the Jenkins master. We can launch n numbers of agents and we can configure which task will be run on which agent server from Jenkins master by assigning the agent to the task.


## Prerequisites :

- 2 linux servers
- Jenkins installed on Master Node 
- Slave Node (agent) machine
- Java (JDK 8 or later) installed on both nodes
- Git → (for job repositories)



## Step → 1 : Install Java on Master Node :

- Jenkins is built on Java so, to install Jenkins we first need to install Java on the linux server.

- Run the below command on the jenkins master node.


```bash
sudo apt update
sudo apt install openjdk-17-jdk
java --version
```


- The above commands will install Java on the Jenkins master node.

## Step → 2 : Install Jenkins on Master Node

- Run the below commands on the Jenkins master node.


```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```

- The above commands will install Jenkins on the Jenkins master node.


## Step → 3 : Install Java on the Agent Node.

- On the agent node we don’t actually need to install the Jenkins however, jenkins only works when java is installed so we just need to install java on the agent node.


- Run the below command to install java on the agent node


```bash
sudo apt update
sudo apt install openjdk-17-jdk
java --version
```

Now, our setup is ready. We will configure the master-agent architecture now.


## Step → 4 : Configuring the Master Agent Setup :

- Go to Jenkins UI and Click on Set up an Agent :

![](./Images/home.png)


- Add the node name asper your choice


![](./Images/node.png)



- Add the below details :

![](./Images/slave.png)

- Add the description as per your need

- **Number of executors :** This indicates that how many parallel jobes this node will execute. As of now I have set it to 1.

- **Remote root directory :** Whenever we create any job in the jenkins it will create workspace in the backend, however we have not installed Jenkins in the agent node so, we need to define any directory for the workspace. As of now I have set it to */home/ubuntu.* 


- **Labels :** Add some label so that we can select node based on the label for executing the job


- **Usage :** Set this parameter to Use the node as much as possible so that we can fully utilise the node


- **Launch method :** Set this parameter to *launch agent Via SSH.* and give Username, Private IP Adderess and Private key.


- **Jenkins Credential Provider** → Add credentials → set *SSH Username with Private Key* and Give Id , Username And Private Key.



- **Host Key Verification Key** → Set *Non Verifying Strategy.*


- **Availability :** Set this parameter to *Keep the agent online as much as possible.* So, it will make sure to keep the node online as much as possible


- Click On Save


-  Now you see your node created Successfully






![](./Images/slave-node.png)


- Terminal output when we create a node

![](./Images/node%20terminal.png)


## Step → 5 : Create New Job on jenkins Master






![](./Images/jenkins-home.png)


Creating a New pull-Job on Jenkins Master and Running on The Slave Machine

Go to Jenkins Master Dashboard → Click on ‘New Item’ → Provide name of the project (e.g. Pull-job-on-node-1) → choose ‘Freestyle project’ → Click ‘OK’






![](./Images/Picture5.png )












## Step → 6 : Configure General Tab 


![](./Images/Picture8.png)

- Source code management
→ Choose git
→ Repository URL: (github repo SSH url)
→ Credentials: Choose Jenkins (jenkins user)



![](./Images/Picture9.png)


![](./Images/Picture10.png)


Build Steps
→ Add build step

```bash
echo $name
echo "pull job is succeed on slave-node"
```


- Click On Save

![](./Images/Picture12.png)

## Step → 7 : Build a Job


- Now Click On Build with Parameters to build a job.


![](./Images/Picture6.png)


- Click On Build


![](./Images/Picture7.png)

- Now, Your Job Build Successfuly.


![](./Images/pull-success.png)

- Console Output :


![](./Images/output.png)


- Pull Directories termainal output :


![](./Images/terminal%20output.png)


## Summary :

This project demonstrates the implementation of a Master-Slave (Agent) architecture in Jenkins, where the slave node is configured to pull and execute jobs defined by the Jenkins master. The job involves cloning a GitHub repository directly on the slave node and performing automated build or script execution tasks.

By offloading the workload from the master to a slave node, Jenkins can handle larger pipelines more efficiently, improve resource usage, and support distributed builds across multiple environments.