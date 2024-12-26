Here are two ways to resolve the instance login issue : 

1) If both instances are in the same subnet and VCN, we can use healthy Instance to access problematic Instance. 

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


Type yes 2 times


![image](https://github.com/user-attachments/assets/88812309-46d0-40b5-aa5d-ec0e303c79e1)


Now go to the problematic instance and Force Reboot in console


![image](https://github.com/user-attachments/assets/8ef3354c-9556-4834-9b0f-9fe66cb3a541)


And then immediately switch to putty and keep pressing esc (escape key) till we get the below screen


![image](https://github.com/user-attachments/assets/8870037c-9240-4a8d-a10f-92bcaa6dcdf0)















