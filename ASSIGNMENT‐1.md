# Q1 : Virtualization:
       
   In Virtualization, the first thing I have done is download and install the Oracle Virtual Box and then I have download the Ubuntu VM from osboxes.org(https://www.osboxes.org/), Image: Ubuntu 23.10 Mantic Minotaur, Type: VirtualBox (VDI) 64bit.

### **Then, I have import the Ubuntu VM in the virtual box by creating a new VM.**
  
### **Here's the Screenshot of the oracle Virtual Box with Ubuntu installed:**

![Virtual Box](https://github.com/8610467370/73772114189/assets/109857892/becfe723-e720-4bff-af7e-4092d57a22f4)

### **This is the login page Screenshot:**

![ubuntu_login](https://github.com/8610467370/73772114189/assets/109857892/4d714660-4949-4603-a622-2be4064e82ce)


















# Q2: Git + GitHub:
  
 Here , first I have created a directory named as **73772114189_sam** and go inside the directory then install Git in the Ubuntu VM by giving the command as **sudo apt install git** and check the git version by giving the command as **git --version** then take the screenshot of git version that I have installed. 
  
   ### **Here's the Screenshot of the git version that I have installed:**

   
![git](https://github.com/8610467370/73772114189/assets/109857892/6aff4b09-3e35-4289-86d3-02cfbc2a0284)

Afterwards, Create GitHub account with personal mail ID and sigin the github page. 
 
   ### **Here's the Screenshot of the github page:**

![loginGITHUB](https://github.com/8610467370/73772114189/assets/109857892/cf6fabb9-ae7f-4436-9755-4041a8622f79)

 Then,I have created a remote repo in Github account with the name as **73772114189** and take the screenshot of the repo.

   ### **Here's the Screenshot of the repository page:**
 
![repoCreate](https://github.com/8610467370/73772114189/assets/109857892/79dfcece-1709-483a-a50f-36f192f0618c)

Then,I have created a file with in the format **73772114189.txt**: 
* 	Name:
* 	Department:
* 	Year:
* 	Register Number:
* 	Area of Interest:

![textFile](https://github.com/8610467370/73772114189/assets/109857892/486f13d8-6809-4bb5-b067-913872af2c4d)


Then , I have add the file **73772114189.txt** to the staging area using the command **git add 73772114189.txt**,and then take the 
screenshot of this.
### **Here's the Screenshot of the git add command:**

![gitadd](https://github.com/8610467370/73772114189/assets/109857892/80a2e657-32e7-4627-95f1-78a459c857c8)

Then, commit the file **73772114189.txt** to the repo named as **73772114189** using the command **git commit -m"73772114189.txt committed successfully"** .Here -m is a message to be saved during commit.

### **Here's the Screenshot of the git commit command:**

![gitcommit](https://github.com/8610467370/73772114189/assets/109857892/a019aa24-3f88-4a64-a0d8-e3647b6a9778)

Finally , push the file **73772114189.txt** from local repo to the remote repo using the command **git remote add origin https://github.com/8610467370/73772114189** and **git push origin master** .And then take the screenshot of this.

### **Here's the Screenshot of the git push origin master command:**

![pushTOorigin](https://github.com/8610467370/73772114189/assets/109857892/253de3bb-1765-43aa-800a-aff7fc61bef4)

Atlast , the file **73772114189.txt** is pushed to the remote repo which is pushed in the repo named as **73772114189**.

### **Here's the Screenshot of the file to be pushed in remote repo:**

![repoTextFile](https://github.com/8610467370/73772114189/assets/109857892/f3a062ad-1468-4bec-9e7c-4b4eb8ba0f32)




# Q3: Jenkins:

Here,first I have Download and install Jenkins in the Ubuntu.It is confirmed by check the version of jenkins by giving the command as **jenkins -- version**.

### **Here's the Screenshot of the jenkins version page:**

![jenkins version](https://github.com/8610467370/73772114189/assets/109857892/248c3b05-df4f-4d9d-b606-639834f3c8a8)

Then, Configure Jenkins with the user name of my register number as **73772114189**.

### **Here's the Screenshot of the jenkins configure page and the jenkins ready page:**

![jenkinsAccount](https://github.com/8610467370/73772114189/assets/109857892/e31113bc-daca-4fe4-b40b-40df96bc6720)

![jenkinsReady](https://github.com/8610467370/73772114189/assets/109857892/2e4aaf84-2a6b-4251-8394-050542b4cc33)



Then, Create a freestyle project with the name of **73772114189_CI_JOB** to display my register number (**73772114189**) using echo command. 

### **Here's the Screenshot of the jenkins freestyle project page that displays the register number as **73772114189**:**

![jenkinsechoOUT](https://github.com/8610467370/73772114189/assets/109857892/bc68d88a-8a7c-48b1-a938-d86911a4d99a)


# Q4: Create react app 

  The First step is to create a basic react app by using the command **npx create-react-app myapp** , then change the directory to myapp by giving the command as **cd myapp** ,then start the development server by using the command as **npm start**.
  
### **Here's the Screenshot of the react app page and the development server page:**

![npx](https://github.com/8610467370/73772114189/assets/109857892/7341be7f-acbf-4883-b4da-ecc77595fcd4)

![npmscucc](https://github.com/8610467370/73772114189/assets/109857892/c599ce88-67a1-4e98-b61e-38320c5f53c8)

![reactdev](https://github.com/8610467370/73772114189/assets/109857892/acb6663b-5868-4b1c-8b2e-0a4a82aec0dd)



The next is to edit the app to display the below mentioned details: 
* 	Name:
* 	Department:
* 	Year:
* 	Register Number:
* 	Area of Interest:

### **Here's the Screenshot of the react app  development server page with the editable content:**

![Screenshot from 2023-12-03 20-11-13](https://github.com/8610467370/73772114189/assets/109857892/25bd86b5-de9a-4895-812a-12a6eb55830d)


Then , the next task is to test the app locally by using the commands **npm install** , **npm run build** , **npm install -g serve** ,**sudo npm install -g pm2** ,and finally **pm2 serve build 8082 --spa** and then take the screenshot .

### **Here's the Screenshot of the locally tested react app:**


![npm build](https://github.com/8610467370/73772114189/assets/109857892/2c4dab9e-3dbd-4d09-bd70-c94cda05e9fc)

![pm28086](https://github.com/8610467370/73772114189/assets/109857892/40b031c0-a4b8-47c3-9032-be9bc1cde2d4)

![succ8086](https://github.com/8610467370/73772114189/assets/109857892/6ccf1cb8-dad4-457a-bb28-17eac12a7afd)

The final step is to delpoy the same app in github pages.It is done using the command **npm run deploy**, before using this we have set the **homepage** ,**predeploy** and **deploy** variables in package.json file.

This is the deployement link:  https://8610467370.github.io/73772114189 

### **Here's the Screenshots of the deployment into github pages:**
![rundeploy](https://github.com/8610467370/73772114189/assets/109857892/556f29ec-64a1-4320-bbd6-b7098addc1d8)

![Screenshot from 2023-12-04 04-24-41](https://github.com/8610467370/73772114189/assets/109857892/a3814728-7f93-49b9-8fcf-172d0497354e)

![Screenshot from 2023-12-04 04-27-26](https://github.com/8610467370/73772114189/assets/109857892/6418e09d-ab6f-4928-8be5-0240800d014c)


![Screenshot from 2023-12-04 04-27-18](https://github.com/8610467370/73772114189/assets/109857892/197a3124-dd02-45ac-a504-5d229b8b3b5a)



# Q5: Deploy the app in Github Pages via Jenkins:


Here, the first task I have done is to create a new freestyle job in Jenkins with the name of **73772114189_REACT_JOB** and then automate the deployment of above created code in this job and the job should be successfully executed. Finally added the screenshot for each step in GitHub Wiki with the topics and commands .

### **Here's the Screenshots of the above Process:**

![ubuntu  Running  - Oracle VM VirtualBox 27-12-2023 14_35_47](https://github.com/8610467370/73772114189/assets/109857892/52c098b8-b84e-407f-9d71-f7c5431fd9dd)
![ubuntu  Running  - Oracle VM VirtualBox 27-12-2023 14_21_48](https://github.com/8610467370/73772114189/assets/109857892/e556c5a5-c289-4ef5-8729-14c34f8805e2)

 
# Q6: Video Creation Assignment: DevOps in 3 Minutes: 

I have create a concise and engaging 3-minute video that provides a comprehensive overview of the tool **Maven **in the given syllabus of DevOps.

### **Here's the URL of the Video I have made on the topic **Maven**:**

https://lnkd.in/gFCHzXi7

   





 
  
