# 1. Attached Volume
# Launch 4 Windows EC2 instances (2 in 1a,  2 in 1b) [Server-1- 1a, Server-2 - 1b,]

<img width="1908" height="936" alt="Screenshot 2026-12-21 at 5 53 52 PM" src="https://github.com/user-attachments/assets/0a480c4c-6e32-4d54-bb45-e2deaef7b60e" />

# 2. Create Additional volumes of 10 GB each and attach to all EC2 instances and Name it properly
  <img width="1914" height="777" alt="Screenshot 2026-12-21 at 5 56 08 PM" src="https://github.com/user-attachments/assets/f88b27cf-27b2-4145-9412-d1795d3fbee2" />

# 3. Create Additional volumes of 10 GB each and attach to all EC2 instances and Name it properly
<img width="1137" height="471" alt="Screenshot 2026-12-21 at 6 12 48 PM" src="https://github.com/user-attachments/assets/2efc448d-499a-40d2-bb62-ee610c889700" />

# . CROSS TASK  - see theory paint Detach Server1 -1a additional volume and attach to server2 ec2 instance as additional volume (using snapshots)

<img width="1759" height="870" alt="Screenshot 2026-12-21 at 6 16 57 PM" src="https://github.com/user-attachments/assets/abfb8578-e23d-47a4-ba2b-ca1067fbeac8" />
# 5. Add additional volume and make it available to the user.(10GB)
<img width="1139" height="460" alt="Screenshot 2026-12-21 at 6 20 43 PM" src="https://github.com/user-attachments/assets/b45da38d-3cee-4993-a71e-343afaaaa334" />
<img width="1139" height="462" alt="Screenshot 2026-12-21 at 6 21 34 PM" src="https://github.com/user-attachments/assets/1c0ffb8d-ee31-4850-8d9b-50e5fab523f2" />

# 6 .Increase the root volume size from 30 GB to 50GB
<img width="609" height="376" alt="Screenshot 2026-12-21 at 6 26 48 PM" src="https://github.com/user-attachments/assets/babf24da-6513-475c-94be-0d08c3d627d9" />

<img width="917" height="384" alt="Screenshot 2026-12-21 at 6 28 29 PM" src="https://github.com/user-attachments/assets/64c813b5-471c-43b9-a008-f68671faed67" />

4. Play with attach and detach volume for Root and Additional volumes
   --> detach 1a root volume and attach it to other new 1a EC2 instance as root vol (same AZ)
   --> detach 1a root vol and attach it to other new 1a EC2 instance as additional vol (same AZ)
7. Life Cycle Manager policy and delete it --> make sure snapshots are created using UTC time (tag





