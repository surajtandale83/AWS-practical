# 1. Launch 2 Ec2 instance with the user data(server1 userdata put it as "My first webiste on server1 and vice versa on server2"
  Copy Code
  ``` 

  #!/bin/bash
  yum install httpd -y 
  service httpd start 
  chkconfig httpd on 
  mkdir /var/www/html 
  echo 'Hey!! This is my First Website on EC2!' > /var/www/html/index.html 
 ```
<img width="1678" height="810" alt="Screenshot 2026-12-22 at 5 06 22 PM" src="https://github.com/user-attachments/assets/e356b4e4-2c0f-4c4f-acff-61a2d217c8a4" />

# Create new Traget group 
<img width="1369" height="851" alt="Screenshot 2026-12-22 at 5 07 43 PM" src="https://github.com/user-attachments/assets/53396e39-8190-45c9-96c8-2f87f2b5cf62" />
<img width="1531" height="831" alt="Screenshot 2026-12-22 at 5 07 52 PM" src="https://github.com/user-attachments/assets/5b5009a3-313e-4a27-994c-fcc775b9725a" />
# . Go to EC2 → Load Balancers → Create load balancer → Application Load Balancer.
    Select Application Load Balancer Option 
    <img width="1453" height="849" alt="Screenshot 2026-12-22 at 5 16 43 PM" src="https://github.com/user-attachments/assets/b35d4b33-7dc6-48f7-bf78-94ad6531334c" />
# . Set the Name, Scheme (Internet-facing for public traffic or Internal for private), and IP address type -IPv4

<img width="1653" height="831" alt="Screenshot 2026-12-22 at 5 19 34 PM" src="https://github.com/user-attachments/assets/f28adc4d-6a8e-4afc-8b2f-95130b9c485e" />

# . Under Network mapping, pick the VPC and subnets from at least two Availability Zones.
<img width="1662" height="814" alt="Screenshot 2026-12-22 at 5 21 08 PM" src="https://github.com/user-attachments/assets/3c8d620f-75f0-4e80-81a5-c76b1f051243" />
# .Attach your ALB Security group(s)
<img width="1628" height="716" alt="Screenshot 2026-12-22 at 5 22 32 PM" src="https://github.com/user-attachments/assets/a230d697-4cea-41af-8811-5d548997a85a" />
# . Click Create load balancer 
<img width="1144" height="569" alt="Screenshot 2026-12-22 at 5 54 26 PM" src="https://github.com/user-attachments/assets/bfb1a9ed-7df9-4462-a611-e6d1f2378324" />
<img width="1101" height="468" alt="Screenshot 2026-12-22 at 5 54 33 PM" src="https://github.com/user-attachments/assets/8d3a7450-cb9f-4a0f-86d6-4a96a5150498" />

# . Explore path based routing (create 4 instances, 2 with /index.html(TG1) and 2 with /admin(TG2) and add rules)
<img width="852" height="694" alt="Screenshot 2026-12-22 at 6 23 41 PM" src="https://github.com/user-attachments/assets/4c7ff559-265c-4bf9-ab4a-e91f7e04958f" />

# Just launch another EC2 instance with below user data and see if it is working or not

```
#!/bin/bash
# Update packages
dnf update -y
# Install Apache HTTP Server
dnf install httpd -y
# Start Apache
systemctl start httpd
# Enable Apache to start automatically on boot
systemctl enable httpd
# Create the web root directory if it doesn't exist
mkdir -p /var/www/html
# Create the website
echo 'Hey!! This is my First Website on EC2!' > /var/www/html/index.html
# Set appropriate permissions
chmod 644 /var/www/html/index.html
echo "Apache web server installed and website created successfully!"
```


