Open the Compute section, go to the instance, and click on the right side of the instance page under Developer Tools to select Cloud Shell.


![image](https://github.com/user-attachments/assets/915b337d-9d9a-41ea-8d21-16a909cfdd9b)


Cloud shell is open


![image](https://github.com/user-attachments/assets/e98ba48b-98a9-49d0-a9d8-17bcebf268bb)

First we will create public and private key using command ssh-keygen
```
ssh-keygen
```


![image](https://github.com/user-attachments/assets/68870bd5-686f-4639-bef3-aec066c76da6)


and now we can see , public & private key is created


![image](https://github.com/user-attachments/assets/bce8d687-9e9f-4532-95c4-5376466505f5)



After that we will copy the public key using cat command


![image](https://github.com/user-attachments/assets/fc3afbac-ad1a-42c8-ad44-b045a048363e)

And then, open the problematic instance (Test_Instance) in the console.

Scroll down, select Console Connection, and then choose the Create Local Connection option



![image](https://github.com/user-attachments/assets/accc3a9b-5c91-4df0-8873-2663f883abae)



![image](https://github.com/user-attachments/assets/54cace13-8d95-41ec-8e5b-7b322c6d0ea2)



Now,

select the Paste Public Key option and paste the public key that we generated in the cloud shell using the ssh-keygen command


![image](https://github.com/user-attachments/assets/74c64601-44d8-4bf4-a35a-6ecbbdef826a)


console connection is created and active

![image](https://github.com/user-attachments/assets/541a9bf7-c4bf-4818-b453-91159d85bc13)


click in three dot in right corner of created console connection and select copy serial console connectuon for linux/mac



![image](https://github.com/user-attachments/assets/6fa214b0-6b48-4daf-a12f-643654ef7375)


And then run that command in cloud shell

(Note: Before running this command, ensure it is executed where the public and private keys were created)



![image](https://github.com/user-attachments/assets/96ea8014-9d9e-4ba0-b884-0ab457cdf34b)


Type yes 2 times


![image](https://github.com/user-attachments/assets/22c972f1-2236-400d-85df-749b84d373ff)


Now go to the problematic instance and Force Reboot in console


![image](https://github.com/user-attachments/assets/e80fa557-5c3f-45c1-8484-3bb6fddaad06)



And then immediately switch to cloud shell and keep pressing esc (escape key) till we get the below screen



![image](https://github.com/user-attachments/assets/862b0b71-1d93-4b6b-81e5-5ebb450da2c5)



Use down arrow to reach to boot manager


![image](https://github.com/user-attachments/assets/3b9884a1-e828-41de-b774-2f43b40d4956)


Press enter


![image](https://github.com/user-attachments/assets/f8bfd38c-6c29-4cab-88c4-c30b42f7b50d)


Press enter And then immediately press esc


![image](https://github.com/user-attachments/assets/ed900bec-a7c5-419b-b2ea-124b23caee57)


Press e


![image](https://github.com/user-attachments/assets/288b1438-1327-41dc-9dd3-86b74a2cb743)


Use right arrow to reach end of line And press space bar and then add init=/bin/bash



![image](https://github.com/user-attachments/assets/9d941531-7fdb-4716-a13f-083191462314)


Press ctrl+x

As we can see, now we are in local host of problematic instance(Test_Instance) from there we can fix the issue in sshd file

But, as we can see in below screen we have Read only permission for sshd_config file

so, first we have to change the permission using /bin/mount -o remount, rw / command

/bin/mount -o remount, rw /


Then, run the copy command to overwrite the original file (sshd_config) with the backup file (sshd_configbkpnew)

cp sshd_configbkpnew sshd_config


![image](https://github.com/user-attachments/assets/c6780dd8-4993-4665-a25c-1dba515bbde0)




![image](https://github.com/user-attachments/assets/1adc4a58-94a0-4555-b15f-9930e227e076)




![image](https://github.com/user-attachments/assets/c9bfd858-85f9-4886-b97e-82204dc2b1c1)



![image](https://github.com/user-attachments/assets/0b5dc9eb-2670-43ca-b26d-e1275fd7997d)


Now, there is no diiference b/w both files

diff sshd_config sshd_configbkp



![image](https://github.com/user-attachments/assets/68ad4c60-95bf-4d48-a351-3c4046329120)


Now, switch to the console and delete the created local connection



![image](https://github.com/user-attachments/assets/91057a79-7f3a-4032-8e68-d267adba2fc5)


Then Force reboot the problematic instance (test_Instance)



![image](https://github.com/user-attachments/assets/500cd354-d838-4aaa-a6cd-6747adbca922)

and you can see in putty we are now out of local host of problematic instance (Test_Instance) and automatically switched to healthy instance (Test_Instance2)




![image](https://github.com/user-attachments/assets/32d4e0e6-44e7-4698-9c67-5fd346ae030f)


Finally, log in to problematic instance with OPC user and reset the password log in for the same


![image](https://github.com/user-attachments/assets/b4bf4f7c-210e-4612-93d7-b75cbe865af0)



