# Steps to Resize Block Volumes

![image](https://github.com/user-attachments/assets/8616b21d-78bf-47dd-bcf2-aaaf346182a4)


![image](https://github.com/user-attachments/assets/ce332608-ebfd-490c-bfc7-4f6aed538551)


![image](https://github.com/user-attachments/assets/a7a20102-69b6-4c13-bb63-f8a816fec186)


![image](https://github.com/user-attachments/assets/bae26e16-a894-4e53-ae8b-8366cc142b25)


![image](https://github.com/user-attachments/assets/6fc52372-c464-4b86-b9e3-cab3b46a029a)




Edit the command as per the current requirement.

sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1

echo "1" | sudo tee /sys/class/block/`readlink /dev/sdb | cut -d'/' -f 2`/device/rescan


![image](https://github.com/user-attachments/assets/07c538d4-6e0a-4ad4-8b21-9dfc5be2fa2e)


As we can see, lv is still not increased

![image](https://github.com/user-attachments/assets/e79f4cbe-f0da-458c-8388-095074f5c026)


![image](https://github.com/user-attachments/assets/7abb09c9-c8bb-4178-ba22-1f5bb53b4252)


Now grow the partition

![image](https://github.com/user-attachments/assets/f1500698-3ef1-432e-92d5-8ab670db6501)


![image](https://github.com/user-attachments/assets/79b5f13c-d3f5-46b7-94aa-57810a580399)


![image](https://github.com/user-attachments/assets/d220272d-73f4-4250-8c5d-b39e3db2e0a9)


![image](https://github.com/user-attachments/assets/e8b36eb9-bcd1-4682-903c-4030a5c13e02)


Pv still display the old volume in allocated PE

![image](https://github.com/user-attachments/assets/9ed2bf65-4443-4ce8-947c-a78662601ec6)


![image](https://github.com/user-attachments/assets/3ee214b0-3642-4f39-be9b-406db1d5efab)


![image](https://github.com/user-attachments/assets/f95ae70d-6df4-4f9c-a157-c51ab699ac6d)


Lv is still not increased

![image](https://github.com/user-attachments/assets/f6c20766-fcb2-44c0-9a5f-efd437d3c81b)


![image](https://github.com/user-attachments/assets/0a458d70-5a9b-4017-a01b-83b4f822167d)


Lv is increased now 

![image](https://github.com/user-attachments/assets/928a0ffe-cb92-4fa9-9f52-70864040ebea)


But df –h still shows the old value

![image](https://github.com/user-attachments/assets/67de4bd9-7c3e-423a-910d-0582e8503f8a)


The last step is to resize the file system to extended 10 gb with right file format

![image](https://github.com/user-attachments/assets/d517a152-bac8-4410-855a-8a740688bc46)


![image](https://github.com/user-attachments/assets/b6e31967-dfe8-4629-9f46-39420a7e4c32)



