# Step 1 : Detach Block Volume

Before detaching the Block volume, 
Please use the steps below to confirm the block volume data on the new instance.

1) Add a test file in the mounted folder /u01

2) Display the total size of the current directory in a human-readable format
 ```
du -sh /u01
```


![image](https://github.com/user-attachments/assets/21df95cb-7ae4-47da-9249-89e4f2b0a9c4)

Run below **commands before unmounting** block volume
```
lsblk
```

```
df -h
```


![image](https://github.com/user-attachments/assets/a3669f8b-2f89-42ec-b9d7-e0f1143b0496)



![image](https://github.com/user-attachments/assets/308d4903-625a-49a2-afb6-1b69ce7f7fa4)


Now **unmount block volume** which is currently mounted at the /u01 directory

```
umount /u01
```


![image](https://github.com/user-attachments/assets/96835f4d-514f-42d0-b884-8a39eb57f2a0)


Again **run below commands** to check volume unmounted or not?

```
lsblk
```

```
df -h
```


![image](https://github.com/user-attachments/assets/eaf71cc3-ef9f-43b9-b146-9c85c0d84cf7)


![image](https://github.com/user-attachments/assets/d4e8761a-5624-4e7e-813f-9242c2e1a46e)


Since the mounted folder is not visible, 
but the volume is still present, 
we will execute the **iSCSI detach command** in PuTTY.






open that particular attached BV in OCI
Go to three dots,

select iSCSI commands & information
and copy **disconnect** command.


![image](https://github.com/user-attachments/assets/34afe933-8b55-49f9-a6d1-73dcaf18c42c)


![image](https://github.com/user-attachments/assets/6f22cd1b-88ba-488f-aa08-2a09f7c6ccb9)


Run the iSCSI detach command in putty


![image](https://github.com/user-attachments/assets/c2492bed-32cf-475d-8fdc-f42f27bce3b8)


and again run lsblk command to check


![image](https://github.com/user-attachments/assets/bf67ec9a-947b-45a6-9870-e0306a0a2055)


so, now block volume is not showing.

Before detaching the volume in OCI, we'll remove the last line from the fstab file that was added during mounting.



![image](https://github.com/user-attachments/assets/8c3b8ee1-47f4-439f-bb1b-ef1efd7f88af)




![image](https://github.com/user-attachments/assets/9503bd35-d870-4a75-8e82-4513f8a82125)

Save & exit
```
:wq!
```


![image](https://github.com/user-attachments/assets/5d3c675b-8b8b-4173-a811-3a15dbc29a22)


Finally we will detach block volume in OCI


![image](https://github.com/user-attachments/assets/625e6438-badf-4dbc-8a70-afdc07de7c4e)


Before proceeding, ensure all the steps listed below are completed. 


and click on **detach volume** .



![image](https://github.com/user-attachments/assets/e542a00f-b59e-4913-88f3-bedb6efa943b)




![image](https://github.com/user-attachments/assets/031d6e98-c697-4246-8cbf-daf21ccdd842)


so, Block volume is detached now.



![image](https://github.com/user-attachments/assets/c7c07bd2-3626-4981-9f94-997f117e7f1c)


# Step 2 : Detach Boot Volume


(a) Terminate the existing instance

* without selecting option of delete the attached boot volume 


![image](https://github.com/user-attachments/assets/9074878c-c1e0-4a4c-bc39-89e448e06511)


# Step 3 : Create New Instance

![image](https://github.com/user-attachments/assets/8f7a48a0-88c4-485b-a72e-62aff8f6fa15)



![image](https://github.com/user-attachments/assets/5b0f6ff4-0373-4355-904b-cb163fa63dd2)


# Step 4 : Replace Boot Volume

"Now, we will **swap the new instance's boot volume** with the one we want to use."

so, for this first we need to **stop** the instance


![image](https://github.com/user-attachments/assets/1243b9db-04ef-4a01-bb5e-ed4c7824aa59)



![image](https://github.com/user-attachments/assets/ca371325-5466-4024-aee6-db5e41ee2b0e)


Once the instance is stopped, we'll click on the **Replace Boot Volume** option and **choose the boot volum**e from the specific **compartment** we want to **swap** with.


![image](https://github.com/user-attachments/assets/26027752-91a6-4c1f-beeb-7627f1abbdaf)



![image](https://github.com/user-attachments/assets/f7f2f50f-32ac-469f-86d7-9cdf57111ccc)


so Now, we successfully replaced boot volume.


![image](https://github.com/user-attachments/assets/841130cf-8ef3-4886-8ba6-a0031807ac8a)



But before starting the instance **Reboot** the instance and than click on **start** option

and after that just login to putty with OPC user and set the password login.



![image](https://github.com/user-attachments/assets/318114d4-2ac6-4bf6-88b6-fd278b1c0f38)

# Step 5 : Attach existing Block Volume to a new instance


## Steps to attach existing Block Volume to a new instance

(1) Browse the Block Volume
Click on the Burger Menu in left side, select storage than go to the Block volumes

(2) Click on Block Volume which we want to attach to new instance

Scroll down on the created block volume page. On the right side, you'll see an option for attached instances.

Click on that, then click on Attach to Instance

(3) Select Attachment type &

access type

(4) Select the instance within the specific compartment

where you want to attach the block volume

Than, click on the attach

(5) To attach volume, open that particular attached BV in OCI
Go to three dots

select iSCSI commands & information

(6) Copy the connect command

(7) Run these commands in the server

After this

(8) Run lsblk command to check whether volume is showing or not

we can check , volume is showing but not mounted to any folder

(9) for mounting the volume

Create a Directory and mount the logical volume “mkdir /u01”

and mount ext4 file system

“mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01

```
mkdir /u01
```

```
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```

![image](https://github.com/user-attachments/assets/3f93d66c-b1d8-40a5-8fff-4dc483295898)



![image](https://github.com/user-attachments/assets/846418aa-0f42-444b-8d56-d33522e08f91)



![image](https://github.com/user-attachments/assets/4466f874-9ac0-47e3-b5a9-00faf0ed220c)


Now we can see the logical volume is mounted.

Mount this volume permanently in /etc/fstab or else after server reboot this volume will be removed.



![image](https://github.com/user-attachments/assets/a20dae65-c0b5-40e6-b3c2-58b2e1292c36)

add in last line of fstab file “/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2”


![image](https://github.com/user-attachments/assets/dd9a87b1-cbaf-4c9a-ad5f-9402edb6d7a3)

run mount –a command


![image](https://github.com/user-attachments/assets/3242fcb1-c7c0-43d8-afbe-1128c5b19e80)


in last, reboot the server and again run df -h and check


![image](https://github.com/user-attachments/assets/edad2be0-569f-4c6b-9fac-3c5c29645b26)









