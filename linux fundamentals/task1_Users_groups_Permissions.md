Linux uses three important concepts:

User:	An individual identity on the system
Group:	A collection of users sharing access permissions
Permission:	Rules determining what users can do with resources

![alt text](images/image.png)

task 1


sudo useradd -m -s /bin/bash tester
sudo useradd -m -s /bin/bash developer
sudo useradd -m -s /bin/bash devops


getent passwd tester
getent passwd developer
getent passwd devops


id tester
id developer
id devops


ls -ld /home/tester /home/developer /home/devops


sudo groupadd project_team

sudo usermod -aG project_team developer
sudo usermod -aG project_team devops

if we omitted "a" from the above commands like sudo usermod -G project_team developer, it would accidently replace the existing groups of the user and only project_team would be his group

To look up the devops user's account details:
getent passwd devops/tester/devops

groups [user] to understand which users are in which all groups 
