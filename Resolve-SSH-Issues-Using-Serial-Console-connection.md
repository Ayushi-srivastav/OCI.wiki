Here are two ways to resolve the instance login issue : 

1) If both instances are in the same subnet, we can use healthy Instance to access problematic Instance. 

2) If problematic instance is not connected to any other instance, we need to use the Cloud Shell feature.

## 1. Access the problematic instance using a healthy instance.


As we can see

We're currently unable to log in to the instance (Test_Instance)

![image](https://github.com/user-attachments/assets/c0de4bcb-63ff-4881-ba84-a5165c8086c0)


![image](https://github.com/user-attachments/assets/b3b7b5da-9645-4263-9bea-fefd95a54251)

So, now we will log in to another healthy instance (Test_Instance2) using PuTTY, 

and from there, we will try to fix the login issue on the problematic instance (Test_Instance)

![image](https://github.com/user-attachments/assets/b5c1c897-b210-49a9-804d-598bffe163a1)


First, we will check if there is any key saved in the authorized keys in **.ssh** folder


![image](https://github.com/user-attachments/assets/0bec0561-68f6-43e1-88cb-6bd5da136974)


If not, then we will **create public and private key** using command **ssh-keygen**

```
ssh-keygen
```

and now we can see , public & private key is created


![image](https://github.com/user-attachments/assets/88fa7a5a-90d5-4459-a54e-f3b1b4003b12)


After that we will **copy the public key** using **cat** command


![image](https://github.com/user-attachments/assets/c337fd62-460f-48ee-8848-54acbcb5110e)



And then, open the **problematic instance** (Test_Instance) in the console. 

Scroll down, select **Console Connection**, and then choose the **Create Local Connection** option



![image](https://github.com/user-attachments/assets/4ad8eeae-7b7e-4adf-8470-b86da7693221)


Now,

select the **Paste Public Key** option and **paste the public key** that we **generated** in the **healthy instance** using the **ssh-keygen** command




![image](https://github.com/user-attachments/assets/e00b1d64-77f8-45f1-a943-8ba32fe1e0c3)



console connection is created and **active**



![image](https://github.com/user-attachments/assets/bf79b791-a473-46dd-abc0-12a781784eed)



click in **three dot** in **right corner of created console connection** and select **copy serial console connectuon for linux/mac**



![image](https://github.com/user-attachments/assets/919c1de7-9beb-4c7f-9d19-b2ca8ec04483)


And then run that command in putty 

(Note: Before running this command, ensure it is executed where the public and private keys were created)


![image](https://github.com/user-attachments/assets/86dddc05-b3e9-4975-94c7-805875d0beab)


Type **yes** 2 times


![image](https://github.com/user-attachments/assets/88812309-46d0-40b5-aa5d-ec0e303c79e1)


Now go to the **problematic instance** and **Force Reboot** in console


![image](https://github.com/user-attachments/assets/8ef3354c-9556-4834-9b0f-9fe66cb3a541)


And then **immediately switch to putty** and **keep pressing esc** (escape key) till we get the below screen


![image](https://github.com/user-attachments/assets/8870037c-9240-4a8d-a10f-92bcaa6dcdf0)


 Use **down arrow** to reach to **boot manager**


![image](https://github.com/user-attachments/assets/1d81e9d3-ad83-4a9e-8396-59dacd573e16)


Press **enter** 


![image](https://github.com/user-attachments/assets/7955aee4-4f47-4901-987b-b4b4c09a11d8)



Press **enter**
And then **immediately press esc**


![image](https://github.com/user-attachments/assets/3cdd1d4c-9d6b-4ad1-8526-efe0a5fd5a2e)


Press ** e**


![image](https://github.com/user-attachments/assets/66e4e496-7ab7-411a-86db-775987e3953a)



Use **right arrow** to reach **end of lin**e
And press **space bar** and then add **init=/bin/bash**



![image](https://github.com/user-attachments/assets/25cc1b33-d6a9-473e-8234-2c827b801d9b)


Press **ctrl+x**



![image](https://github.com/user-attachments/assets/a7e4b5ed-2a48-4a5e-97fa-3359c46fbc0c)


As we can see, now we are in **local host** of **problematic instance**(Test_Instance)
from there we can **fix the issue in sshd file**

But, as we can see in below screen 
we have **Read only permission** for **sshd_config** file

so, first we have to **change the permission** using **/bin/mount -o remount, rw /** command

```
/bin/mount -o remount, rw /
```


Then,
run the **copy** command to overwrite the original file (sshd_config) with the backup file (sshd_configbkp)

```
cp sshd_configbkp sshd_config
```


![image](https://github.com/user-attachments/assets/0685b12c-7652-48d5-9bf2-6e5c176c821c)



Now, there is no **diiference** b/w both files

```
diff sshd_config sshd_configbkp
```

Lastly
**restart** the **sshd service**

```
systemctl restart sshd
```


![image](https://github.com/user-attachments/assets/f400a709-450b-41c5-90a3-1abe83a52055)



Now,
switch to the console and **delete** the **created local connection**


![image](https://github.com/user-attachments/assets/01193d18-515f-4e98-b2cf-bdff484c311e)


![image](https://github.com/user-attachments/assets/264f1fa8-92ad-47e7-8be4-5c4f35423376)

Then
**Force reboot** the **problematic instance** (test_Instance)


![image](https://github.com/user-attachments/assets/73e8780e-65e4-4274-bb85-3192deff3e38)


and you can see in putty
we are now out of local host of problematic instance (Test_Instance) and automatically switched to healthy instance (Test_Instance2)


![image](https://github.com/user-attachments/assets/6c6b469d-aa80-4451-8b24-98d9d2e55bd5)


Finally,
try to log in to problematic instance with **OPC** user and reset the password log in for the same

![image](https://github.com/user-attachments/assets/5bb79d45-dc97-45e1-90d1-6202e6ff13a8)



























