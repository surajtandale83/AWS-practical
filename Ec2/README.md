EC2
=======

# 1. Launch Linux-1 Instance and go through all options while launching EC2 instance
<img width="776" height="903" alt="Screenshot" src="https://github.com/user-attachments/assets/39222119-284c-4621-ab9e-790b3f472574" />

# 2. Launch Windows EC2 instance with Termination Protection
<img width="1909" height="583" alt="Screenshot 2026-12-20 at 9 37 34 AM" src="https://github.com/user-attachments/assets/ef81081c-6799-451e-8108-529f446c63b8" />

# 3. Launch another Linux-2 EC2 instance with STOP protection
<img width="1903" height="563" alt="Screenshot 2026-12-20 at 9 39 46 AM" src="https://github.com/user-attachments/assets/d51a1e3f-2ee1-4809-9b1c-d8644324c3de" />


# 4. Stop Linux-2 EC2 instance and see . If not stopping, disable stop protection and stop
<img width="1680" height="624" alt="Screenshot 2026-12-20 at 9 41 15 AM" src="https://github.com/user-attachments/assets/e7228f60-9849-47fa-bf27-3ae5120d60b7" />


# 5. Stop the EC2 instance and check the status
<img width="1807" height="545" alt="Screenshot 2026-12-20 at 9 42 26 AM" src="https://github.com/user-attachments/assets/4b0b0f04-4f37-4310-b7d9-adcf01541ad3" />

# 6. Start the EC2 instance and check the status
<img width="1804" height="605" alt="Screenshot 2026-12-20 at 9 43 38 AM" src="https://github.com/user-attachments/assets/9d54bc02-0116-48f6-9599-cb94257fa8f1" />

# 7. Reboot the EC2 instance and check the status -- ?
<img width="1801" height="509" alt="Screenshot 2026-12-20 at 9 45 24 AM" src="https://github.com/user-attachments/assets/af10644e-2970-4077-a4d5-6835c637f576" />

  
8. Terminate Windows EC2 instances
# 9. If you are not able to Terminate, Disable Terminate Protection Option --> Instance settings. --> Change termination protection --> Uncheck Enable
<img width="1680" height="624" alt="Screenshot 2026-12-20 at 9 41 15 AM" src="https://github.com/user-attachments/assets/c7292676-8614-4e0f-83f7-3092ce8854d2" />


# 10. Launch Linux-3 EC2 instance with Termination Protection and try to STOP and see if it is STOPPING as we have selected Termination Protection .
<img width="1903" height="563" alt="Screenshot 2026-12-20 at 9 39 46 AM" src="https://github.com/user-attachments/assets/d51a1e3f-2ee1-4809-9b1c-d8644324c3de" />
    
# 12. Launch Linux-4 EC2 instance with STOP protection and try to Terminate and see as if we selected STOP Protection.
<img width="1903" height="563" alt="Screenshot 2026-12-20 at 9 39 46 AM" src="https://github.com/user-attachments/assets/d51a1e3f-2ee1-4809-9b1c-d8644324c3de" />


# 13. Make Sure all EC2 instances are Terminated. Go to Dashboard and see everything is 0 expect Key-Pair and Security Group.
<img width="1211" height="655" alt="Screenshot 2026-12-20 at 9 53 21 AM" src="https://github.com/user-attachments/assets/10ba07aa-60f9-4627-bc84-2b0594eda5e1" />


Instance which are in Terminate state will get disappeared after 15 to 20 mins.

# 14 .COnnect to Linux / MAC  Machine using Termninal - Open Cmd Prompt --> Go to where the PEM file path --> paste the connect command [Instance --> Connect --> SSH Client]

<img width="872" height="498" alt="Screenshot 2026-12-20 at 10 01 28 AM" src="https://github.com/user-attachments/assets/252fec83-2864-4306-9dfe-4285b050ac0c" />

# 15 . Try to stop and start and reboot EC2 instance --> public IP changes or not 

<img width="1685" height="812" alt="Screenshot 2026-12-20 at 10 04 13 AM" src="https://github.com/user-attachments/assets/9c2bb9f3-f71b-4b13-beb0-da11b2b3af33" />

<img width="1675" height="733" alt="Screenshot 2026-12-20 at 10 05 11 AM" src="https://github.com/user-attachments/assets/ee73cb25-7060-4ed6-99a2-f7380fbdf3c0" />


# 16.  Create Linux Launch template  and launch EC2 instances from it and then and delete it (launch ec2 instances from template)

<img width="1251" height="761" alt="Screenshot 2026-12-20 at 10 16 13 AM" src="https://github.com/user-attachments/assets/d1c38950-f9f1-403d-a579-a4312c652126" />

<img width="1744" height="489" alt="Screenshot 2026-12-20 at 10 16 45 AM" src="https://github.com/user-attachments/assets/a455ced5-f571-49a3-95a6-893ddfb1f651" />


# 17. Launch EC2 instance with Launch more like this option
<img width="1901" height="829" alt="Screenshot 2026-12-20 at 10 20 19 AM" src="https://github.com/user-attachments/assets/ac4ba91e-fa54-4aea-9314-812aa643cd6a" />

# 18. Delete Launch Template

<img width="1895" height="973" alt="Screenshot 2026-12-20 at 10 24 50 AM" src="https://github.com/user-attachments/assets/e6f27fd1-ac8f-4d47-a7e9-46aa19239cac" />
