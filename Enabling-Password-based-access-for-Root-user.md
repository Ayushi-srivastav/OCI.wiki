# Steps to enable password access

## Step 1 : Open putty 

1) Open Putty App

Paste **Public IP** under **session** category

![image](https://github.com/user-attachments/assets/6b335e58-cb75-4b69-8b3c-1608f86c037e)

2) Select **location** for **putty log file** under **Logging** category

![image](https://github.com/user-attachments/assets/807a4e7d-4e1f-4f7c-ad37-d5611d53d1a5)

3) Browse and select **private PPK** format key file under **Auth** category under **SSH**

![image](https://github.com/user-attachments/assets/270bafa6-9350-4f9b-bebd-a650c8b300cc)

And click on **Open**

Now Putty is open.

## Step 2 : Switch from opc user to root user

as we are login first time, we will login from opc user

![image](https://github.com/user-attachments/assets/6606e73b-b1b7-4ccb-91e7-f50d193489a0)

1) Switch to root user

```
Sudo su -root
```

![image](https://github.com/user-attachments/assets/7fcd8b49-7a0b-4bbc-9ac0-fad7a844ce56)

2) Now set password for root user

```
passwd root
```

and then write password.


![image](https://github.com/user-attachments/assets/9c2c832f-1c0f-40ec-b32a-25313d46044f)


## Step 3 : Enable password based login


1) Go to the **ssh** service under **etc** directory

```
cd /etc/ssh
```

and **list** all **files & directories** in ssh

```
ls -lrth
```

2) Now take **backup** of **sshd_config** file using copy command

```
cp sshd_config sshd_config_bkp
```

*sshd_config_bkp  (backup file name)

and again list all files & directories to check backup file is created or not.

```
ls -lrth
```


![image](https://github.com/user-attachments/assets/d5eef06d-364a-41fa-beb1-1f021bc55bc7)


3) After taking backup, we can **view** the sshd_config file and **edit** it

```
vi sshd_config
```


![image](https://github.com/user-attachments/assets/95f76ed0-4bd6-48f6-a4c6-769eeb6b3111)


4) **Search** for **password authentication** and **change it to yes**, using **Insert** Button.


![image](https://github.com/user-attachments/assets/624cdff0-e1e4-41e1-ad3b-1865cda14a9b)


And **add** **allowusers root** in the **last of the file**.


![image](https://github.com/user-attachments/assets/3881972d-0a26-49f0-bc81-f64669df54c9)


To **save the file** 
 
 ```
:wq!
```    

   (shift+: wq!)
 

 ```
enter
```


![image](https://github.com/user-attachments/assets/db880e57-66f7-4c0d-aa5a-207418c68a53)



5) check **difference** between both files before restarting the server


```
diff sshd_config sshd_config_bkp
```




![image](https://github.com/user-attachments/assets/e9aea500-4562-44b9-9ae2-cc14551ae975)




6) Now **check the status** of the server as well



```
systemctl status sshd
```





![image](https://github.com/user-attachments/assets/cd4a2095-4260-4c34-877b-dc151ea21b90)



7) lastly **Restart** the server 





```
systemctl restart sshd
```




![image](https://github.com/user-attachments/assets/a1ca413e-03d2-49f8-adc2-b7a6af61c3c5)




8) Before logging out of the current session, keep it open and **log in** from a **new session**.



![image](https://github.com/user-attachments/assets/d6b62f37-19a6-4dad-82b7-bc5c9ce664a1)




If the new session opens successfully, you can log out. If not, try to fix the error in the sshd file while in the current session.







