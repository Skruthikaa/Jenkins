
# Jenkins Installation and Configuration on AWS EC2 

This document provides a **detailed and visually rich guide** to install, configure, and set up Jenkins on an **AWS EC2 instance**. 

---

## **Step 1: Create EC2 Instance and Open Port 8080**

* Launch a new **EC2 instance** (Ubuntu 22.04 recommended).
* Open **port 8080** in the **security group** to allow Jenkins web access.
* Also, ensure **port 22 (SSH)** is open for terminal access.

<img width="1919" height="808" alt="Image" src="https://github.com/user-attachments/assets/fdcfce7d-575d-4d61-a569-8a411855467f" />

<img width="1919" height="782" alt="Image" src="https://github.com/user-attachments/assets/a3cd10c6-7d0a-4766-8156-b6cc5ab1ad29" />

<img width="1919" height="760" alt="Image" src="https://github.com/user-attachments/assets/0478b0ac-a0bb-49c5-9236-4ed5eace78eb" />

---

## **Step 2: Connect to the EC2 Instance via SSH**

Once your instance is running, copy the SSH command from the EC2 console and connect to your terminal.

```bash
ssh -i <your-key>.pem ubuntu@<public-ip>
```

<img width="1469" height="403" alt="Image" src="https://github.com/user-attachments/assets/9123d853-95bd-42ee-9077-1d56fabbfbfc" />

---

## **Step 3: Check and Install Java**

Jenkins requires Java to run. Check if Java is installed:

```bash
java -version
```

If not installed, install the latest Java version:

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

<img width="1462" height="750" alt="Image" src="https://github.com/user-attachments/assets/5138a20b-eb78-4107-9cfb-459063cd9cb2" />

<img width="1467" height="212" alt="Image" src="https://github.com/user-attachments/assets/67e9f869-aba2-4bf3-9848-5c7471d7cd0b" />

---

## **Step 4: Install Jenkins (Using Debian GPG Key Method)**

Jenkins cannot be installed directly from Ubuntu’s default repository because it is an open-source Debian-distributed system.

To install Jenkins, follow the official **Long Term Support (LTS)** version guide.

### **Add the Jenkins GPG Key and Repository:**

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

### **Update and Install Jenkins:**

```bash
sudo apt update
sudo apt install jenkins -y
```

<img width="1918" height="876" alt="Image" src="https://github.com/user-attachments/assets/aaab1920-2e17-4e87-b66d-1210857472ce" />

<img width="1469" height="606" alt="Image" src="https://github.com/user-attachments/assets/e592b388-cc82-458c-8ece-c58d90f4c8f2" />

<img width="1469" height="744" alt="Image" src="https://github.com/user-attachments/assets/e53e4161-94e5-441f-afe5-34c59e5e8561" />

---

## **Step 5: Enable, Start, and Check Jenkins Status**

After installation, enable Jenkins to start automatically on boot and verify its status:

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

<img width="1458" height="733" alt="Image" src="https://github.com/user-attachments/assets/7ebc6d14-0d35-495e-ad89-76a04efa3781" />

---

## **Step 6: Verify Port 8080 is Open**

Check if Jenkins is running on port 8080 using the following command:

```bash
sudo apt install net-tools -y
sudo netstat -ntpl
```

<img width="1466" height="271" alt="Image" src="https://github.com/user-attachments/assets/1422f727-13f9-4c0a-bd8e-2a19735b5a31" />

---

## **Step 7: Access Jenkins Dashboard**

Open your browser and go to:

```
http://<your-public-ip>:8080
```

You will see the **Jenkins initial setup screen**.

<img width="1232" height="868" alt="Image" src="https://github.com/user-attachments/assets/ee78f044-606b-415a-ab11-a5987c172433" />

---

## **Step 8: Retrieve Jenkins Administrator Password**

To unlock Jenkins, retrieve the admin password using this command:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

<img width="1474" height="412" alt="Image" src="https://github.com/user-attachments/assets/b2b9d3c1-5c6b-43a7-bc0e-bbae78057b21" />

Paste the password into the Jenkins unlock page and click **Continue**.

---

## **Step 9: Install Suggested Plugins**

Select **Install suggested plugins** when prompted.

<img width="1232" height="656" alt="Image" src="https://github.com/user-attachments/assets/0c063026-ee06-4bab-a3b6-d25980c32918" />

<img width="1241" height="847" alt="Image" src="https://github.com/user-attachments/assets/4716c3e1-19bb-4e0a-88e3-150b3e2c64bd" />

---

## **Step 10: Create Admin Credentials and Configure Instance**

Once plugin installation is complete, create an admin account with credentials and proceed.

<img width="1917" height="942" alt="Image" src="https://github.com/user-attachments/assets/ec4c139b-340d-4666-8bd8-4eae5ecb3134" />

Then Jenkins will show the instance configuration URL — confirm and continue.

<img width="1245" height="850" alt="Image" src="https://github.com/user-attachments/assets/1424b279-31a4-46b9-8daf-08a9943d3761" />

---

## **Step 11: Explore Jenkins Dashboard**

Once Jenkins setup is complete, you will be redirected to the main Jenkins dashboard.

<img width="1918" height="819" alt="Image" src="https://github.com/user-attachments/assets/09467d4b-a7dc-4630-b49a-12ce3071cb60" />

---

## **Step 12: Create and Manage Users**

Go to **Manage Jenkins → Users**, and create a new user account for better access control.

<img width="1917" height="442" alt="Image" src="https://github.com/user-attachments/assets/b740b8ec-d30a-40e9-b746-232bde7bd0dd" />

<img width="1919" height="882" alt="Image" src="https://github.com/user-attachments/assets/05e78f9d-6830-45f1-906b-706777ae9b4b" />

<img width="1919" height="524" alt="Image" src="https://github.com/user-attachments/assets/1bc9d52f-0851-41d2-9e8a-e73f2904c343" />

---

## **Step 13: Create a New Jenkins Job**

1. Go to **Dashboard → New Item**.
2. Select **Freestyle Project**.
3. Provide a name and description.
4. Select **SCM as None** for now.

<img width="1919" height="743" alt="Image" src="https://github.com/user-attachments/assets/1637db76-5faf-4bb9-b774-6cf32be73c55" />

<img width="1914" height="816" alt="Image" src="https://github.com/user-attachments/assets/958aa168-ea68-4704-a07e-daa47fea9b15" />

<img width="1919" height="905" alt="Image" src="https://github.com/user-attachments/assets/e9661d7e-e8b7-4a66-a641-13715fc9bb96" />

---

## **Step 14: View Created Job and Description**

After saving, your new Jenkins job will appear on the dashboard.

<img width="1919" height="816" alt="Image" src="https://github.com/user-attachments/assets/61eafaaa-087e-41b4-a397-4321143c83de" />

Click the job name to view the job details and the description you added.

<img width="1919" height="766" alt="Image" src="https://github.com/user-attachments/assets/414cf855-b772-439c-a1cf-1e9a230f4b20" />

---

✅ **Final Outcome**


