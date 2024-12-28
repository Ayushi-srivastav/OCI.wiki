# Step 1 : Create Block volumes in OCI



1. Browse the Block Volume


Click on the Burger Menu in left side, select **storage** than go to the **Block volumes**


![image](https://github.com/user-attachments/assets/5e9e194e-c85e-45a0-a924-af52c18171b0)


2. Click on **create Block Volume**


![image](https://github.com/user-attachments/assets/89b180c3-3b1c-448c-8e96-04db921f8813)


3. **Fill all the required fields** to create Block volume

    (a) Enter **Block Volume name**

    (b) Select **compartment**

    (c) select **Availability domain** (AD must be same as instance) 
 
    (d) enter **volume size**


![image](https://github.com/user-attachments/assets/38659b18-6db5-4011-b0b7-7b3244fc4850)



![image](https://github.com/user-attachments/assets/ab338efc-dafd-4031-9daa-9ca8c51c149f)

    
(e) choose **backup policy**


![image](https://github.com/user-attachments/assets/ff31df55-eebd-4676-968d-9fecdf0294af)

(f) select **cross region replication**

(g) select **volume encryption**

and click on **create block volume**


![image](https://github.com/user-attachments/assets/99bbb178-8542-4170-aebf-97b6ccee5ba3)


Now, Block volume is created


![image](https://github.com/user-attachments/assets/42d62cfd-8109-4660-adc0-b475fa4640c8)


#  Step 2 : Attach Block volumes in OCI




1. Scroll down on the created block volume page. On the right side, you'll see an option for **attached instances**.

   Click on that, then click on **Attach to Instance**


![image](https://github.com/user-attachments/assets/0de0235f-e803-4fd6-992b-10847aff7b49)


2. Select **Attachment type** &
  
   **access type**


![image](https://github.com/user-attachments/assets/57e85c8e-f4a0-4a27-abff-79b86a76fb0c)


3. Select the **instance** within the specific **compartment**

   where you want to attach the block volume

 Than, click on the **attach**


![image](https://github.com/user-attachments/assets/fae06fdd-c9de-4034-97d6-3fc3caf2d5e0)



# Step 3 : Attach Block Volume via Putty

1. Run lsblk command to check the existing volumes in the server


```
lsblk
```

![image](https://github.com/user-attachments/assets/5557eb44-4016-498e-9a5e-ef9090752b81)

2. To attach new volume,open that particular attached BV in OCI 

Go to three dots 

select iSCSI commands & information


![image](https://github.com/user-attachments/assets/8e23b6ee-554b-414e-b095-249e1f2fc9e7)

Copy the connect command


![image](https://github.com/user-attachments/assets/a8a629bb-c656-49eb-b547-851a0994f627)

Run these commands in the server


![image](https://github.com/user-attachments/assets/27fbde1c-e1e1-49e3-81c9-eb1e8524ed25)

After this 

again Run lsblk command to check whether new volume is created or not


```
lsblk
```


we can check , one new volume is created



![image](https://github.com/user-attachments/assets/7d1cb929-3759-4355-b271-ca4991f5d84c)

We can run df –h command to check if this volume is showing or not

```
df -h
```


![image](https://github.com/user-attachments/assets/1d052d94-cdb5-460c-88c0-f0ec30ff7da6)


It is still not showing so now we have to mount this volume to be ready to be used.



# Step 4 : Mounting Block Volumes for Immediate Use

1. Create a new partition


 Format the Disk
  
  Run fdisk /dev/sdb command , and type m for help

```
fdisk /dev/sdb
```




![image](https://github.com/user-attachments/assets/e2021363-985c-412a-904d-c154efb89b7e)


![image](https://github.com/user-attachments/assets/728344b6-9842-4274-8c93-32d6f4d8be42)


Type “n” to create a new partition

select default
and type "w"


![image](https://github.com/user-attachments/assets/0a6729b4-47e3-41a0-9014-db551478475e)


![image](https://github.com/user-attachments/assets/81baac39-2d71-4364-bbbc-d7db23b541d3)

2. Create a Physical Volume


```
pvcreate /dev/sdb1
```


![image](https://github.com/user-attachments/assets/71d373fc-e1c9-4e18-8c83-c4724bf229c9)

To display the physical volume created,


```
pvdisplay /dev/sdb1
```


![image](https://github.com/user-attachments/assets/5097231c-b41a-45a4-9fc0-ec6c07e1ef95)

3. Create a Volume Group

```
vgcreate vg_u01 /dev/sdb1
```



![image](https://github.com/user-attachments/assets/5b9f756f-bdb4-40f6-9502-9a48964001e9)

Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent

```
vgdisplay vg_u01
```


![image](https://github.com/user-attachments/assets/244a08f1-be3a-4cc9-aed6-1972a91164a8)

4. Create a logical volume and map it to our volume group

```
lvcreate -l 12799 -n lv_u01 vg_u01
```


![image](https://github.com/user-attachments/assets/2d4ddf42-6865-4377-9746-0b5eb59c40e3)


The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of approximately 51.2GB (12799 extents * 4MB per extent).

to check the size of created lv
run lsblk 

```
lsblk
```


![image](https://github.com/user-attachments/assets/d33dc894-92db-4773-8597-244dea83aa51)

```
ls -l /dev/mapper/vg_u01-lv_u01
```


![image](https://github.com/user-attachments/assets/f1120981-e605-4d10-83eb-d606068ad3ba)

Logical volume is created inside our volume group.


5. Format this logical volume using a file system

```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```


![image](https://github.com/user-attachments/assets/5d33784c-4537-4233-a57d-7caa9ad691dd)


Create a Directory and mount the logical volume
“mkdir /u01”

and mount ext4 file system 

“mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01

```
mkdir /u01
```

```
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```


![image](https://github.com/user-attachments/assets/0cf0cf3d-ddc3-4a7b-a648-ea1bfc0b9bb4)


![image](https://github.com/user-attachments/assets/7a358588-cc3a-4c14-9fe2-2f35cc74f55b)


![image](https://github.com/user-attachments/assets/d6b52825-adef-4045-ad30-346b1e2488c7)


![image](https://github.com/user-attachments/assets/12e68767-34da-4f1f-84da-2f1fd23faabb)

Now we can see the logical volume is mounted.

6. Mount this volume permanently in /etc/fstab or else after server reboot this volume will be removed.

```
vi /etc/fstab
```


![image](https://github.com/user-attachments/assets/466c8484-c0d3-44ae-a4bf-3ff23fc01e58)

add in last line of fstab file “/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2”


```
/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2
```
and

```
:wq!
```


![image](https://github.com/user-attachments/assets/7abadfb7-304a-4a15-8c9d-3784dea8b1e2)

run mount –a command

```
mount -a
```


![image](https://github.com/user-attachments/assets/14e9c0d3-9543-4c1f-a0c5-0e6b29614b37)

```
df -h
```


![image](https://github.com/user-attachments/assets/5a66d8b0-3ea7-4d21-a70d-6cb02303b672)


in last,
reboot the server and again run df -h and check

```
df -h
```



