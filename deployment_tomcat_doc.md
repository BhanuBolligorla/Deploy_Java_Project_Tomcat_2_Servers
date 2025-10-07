# Deploying a Java Based Application in Tomcat

## Maven is in one Server and deploying application in another server

### Prerequsites :
 
  * Server
  * Java
  * Maven
  * Tomcat

### Steps to Create Ubuntu VM in AWS (EC2)

   1. Log in to AWS
   
   
* Go to AWS Management Console
* Sign in with your AWS account.

2. Go to EC2 Service

* In the search bar, type EC2.

* Click on EC2 (Elastic Compute Cloud).

3. Launch an Instance

* Click Launch Instance.

* Enter a name for your VM (e.g., Ubuntu-VM).

4. Choose Ubuntu AMI (OS)

* Under Application and OS Images (AMI), search for Ubuntu.

* Select the latest Ubuntu Server 22.04 LTS (Free Tier eligible).

5. Choose Instance Type

* For testing/documentation, choose t2.micro (Free Tier eligible).

6. Create / Select Key Pair

* A key pair is needed to connect via SSH.

* If you don’t have one:

* Click Create new key pair.

* Download the .pem file (keep it safe).

7. Configure Network Settings

* In Network settings, allow SSH (port 22) so you can connect.

8. Launch Instance

* Click Launch Instance.

* AWS will start creating your VM.

9. Connect to Your Ubuntu VM

* Go back to EC2 Dashboard → Instances.

* Select your instance → Click Connect.

* AWS shows how to connect:

  Example SSH command:
     
      ssh -i "your-key.pem" ubuntu@<Public-IP-of-Instance>
  Replace your-key.pem with your downloaded key and <Public-IP> with your instance’s IP.

Now you have a running Ubuntu VM in AWS.

You can install software, deploy apps, or use it for documentation.

### Installing Java, Maven and Building of application :

### After Connecting to Ubuntu VM

1. Update the System

   Always update packages before installing new software:
   
       sudo apt update -y

      ![preview](Images/1.PNG)
   
       sudo apt upgrade -y
       
      ![preview](Images/2.PNG)

2. Install Java (OpenJDK 11 or 17)

Ubuntu provides OpenJDK by default. Let’s install Java 17 (commonly used):

    sudo apt install openjdk-17-jre-headless

  ![preview](Images/3.PNG)

Check Java version:

    java --version

   ![preview](Images/4.PNG)

3. Install Maven

Maven is needed to build Java projects:

    sudo apt install maven -y

  ![preview](Images/5.PNG)

Check Maven version:

    mvn -v

  ![preview](Images/6.PNG)

4. Clone Your Project (from GitHub)

If your application source code is in GitHub:

     sudo git clone https://github.com/akracad/JavaWebCalculator.git

![preview](Images/7.PNG)

Then move into the project folder:

     cd JavaWebCalculator

  ![preview](Images/8.PNG)

5. Build the Application with Maven

Inside the project directory:

    mvn clean install

  ![preview](Images/9.PNG)

  This will:

 * Download dependencies.

* Compile the code.

* Package it into a .jar or .war file (depending on your project).

6. Locate the Artifact

After build success, check:

    ls target/

You’ll find your .jar or .war file here (example: myapp-1.0-SNAPSHOT.jar).

![preview](Images/10.PNG)


### Deploying in tomcat :
 
 Now create another server and install java and tomcat

 In the New Server

 1. Install Tomcat

 Note : To install tomcat we need some prerequesites that is Java 
  
  * First Install Java 

use Official Documentation of Tomcat to install. there copy the link and run the below command.

   
    wget https://dlcdn.apache.org/tomcat/tomcat-11/v11.0.11/bin/apache-tomcat-11.0.11.tar.gz

  ![preview](Images/11.PNG)

 * This is tar file , now we need to extract the tar file 

       tar -xvf apache-tomcat-11.0.11.tar.gz

  ![preview](Images/12.PNG)

  * Now we have to start tomcat

  To start tomcat in the tomcat folder structure there is an folder called bin

  ![preview](Images/13.PNG)

    sh startup.sh
   It will start tomcat

   ![preview](Images/14.PNG)

   ![preview](Images/15.PNG)

### Now we need to transfer aertifact from one server to other server 

In the first server generate the key

    ssh-keygen

  ![preview](Images/16.PNG)

Now It will generate public key and Private Key

Copy Public Key

 ![preview](Images/17.PNG)

 Now paste this key in authorised keys of second server

  ![preview](Images/18.PNG)

  Now It will make connection between the two servers

Now from the first server 

    scp ~/JavaWebCalculator/target/*.war ubuntu@18.234.109.99:~/apache-tomcat-11.0.11/webapps

Now It will transfer file to the second server

![preview](Images/19.PNG)

In the browser paste your second server Public Ip and port number 8080 and the application name .

It will expose our application 

Now we deployed Successfully

![preview](Images/20.PNG)
