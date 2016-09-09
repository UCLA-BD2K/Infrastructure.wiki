Remember to associate an Elastic IP to the server

##Log in
ssh -i [path of pem key] ubuntu@[host]

##Creating new accounts
sudo adduser [username]


##Give sudo access
sudo usermod -a -G sudo [username]

##Change sudoers file
`sudo visudo`
add line
`[username]	ALL=(ALL)	NOPASSWD:ALL`
`save`

`sudo vi /etc/ssh/sshd_config`
change PasswordAuthentication no
to PasswordAuthentication yes

restart ssh
sudo service ssh restart





##Install Docker
https://docs.docker.com/installation/ubuntulinux/



##Attaching the EBS volume
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html