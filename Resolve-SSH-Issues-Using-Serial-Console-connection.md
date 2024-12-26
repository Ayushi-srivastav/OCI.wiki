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











