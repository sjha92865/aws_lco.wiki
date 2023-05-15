Welcome to the aws_lco Wiki!
* nat gateway is used to access the internet for all ec2s launched inside that pvt subnet/s.
* aws itself allocates a public ip to it which can be associated on the go.
* you need to add route of nat gateway in private route table of vpc, so any ec2 inside the pvt subnet can connect to internet.
* it's not dependent on subnet bcz you know pvt route get associated with multiple subnets and then they become pvt, bcz in that table there is no entry for igw(internet gateway).
