# Steps to enable password access

## Open putty 

1) Open Putty App

Paste **Public IP** under **session** category

![image](https://github.com/user-attachments/assets/6b335e58-cb75-4b69-8b3c-1608f86c037e)

2) Select **location** for **putty log file** under **Logging** category

![image](https://github.com/user-attachments/assets/807a4e7d-4e1f-4f7c-ad37-d5611d53d1a5)

3) Browse and select **private PPK** format key file under **Auth** category under **SSH**

![image](https://github.com/user-attachments/assets/270bafa6-9350-4f9b-bebd-a650c8b300cc)

And click on **Open**

Now Putty is open.

## Switch from opc user to root user

as we are login first time, we will login from opc user

![image](https://github.com/user-attachments/assets/6606e73b-b1b7-4ccb-91e7-f50d193489a0)

1) Switch to root user

```Sudo su -root```

![image](https://github.com/user-attachments/assets/7fcd8b49-7a0b-4bbc-9ac0-fad7a844ce56)

2) Now set password for root user

```passwd root```

and then write password.


![image](https://github.com/user-attachments/assets/9c2c832f-1c0f-40ec-b32a-25313d46044f)


3) than go to the **ssh** service under **etc** directory

```cd /etc/ssh```

and **list** all **files & directories** in ssh

```ls -lrth```

4) Now take **backup** of **sshd_config** file using copy command

```cp sshd_config sshd_config_bkp```

*sshd_config_bkp - backup file name

and again list all files & directories to check backup file is created or not.

```ls -lrth```


![image](https://github.com/user-attachments/assets/d5eef06d-364a-41fa-beb1-1f021bc55bc7)


5) After taking backup, we can view the sshd_config file and edit it

```vi sshd_config```


![image](https://github.com/user-attachments/assets/95f76ed0-4bd6-48f6-a4c6-769eeb6b3111)

6) Search for password authentication and change it to yes, using Insert Button.


![image](https://github.com/user-attachments/assets/624cdff0-e1e4-41e1-ad3b-1865cda14a9b)

And add “allowusers root” in the last of the file.


![image](https://github.com/user-attachments/assets/3881972d-0a26-49f0-bc81-f64669df54c9)

To save the file  
 :wq!       (shift+: wq!) 
 enter

![image](https://github.com/user-attachments/assets/c9a849c5-a742-4538-acc0-b5ee22abd4e4)

Now Reboot the server , click reboot in OCI server








