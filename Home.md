Welcome to the aws_lco Wiki!
* nat is always launched in public subnet.
* nat gateway is used to access the internet for all ec2s launched inside pvt subnet/s.
* aws itself allocates a public ip to it which can be associated on the go.
* you need to add route of nat gateway in private route table of vpc, so any ec2 inside the pvt subnet/s can connect to internet.
* it's not dependent on subnet bcz you know pvt route get associated with multiple subnets and then they become pvt, bcz in that table there is no entry for igw(internet gateway).
* above all things are told bcz we have a single pvt route table for all subnets but we could have a separate route table for each az's subnet whether it may be public or prvt. see lco vpc video 7.
Note:
*igw is created and associated with vpc and then added to all or one public route table.
Imp:
* we should have created public and pvt security group as well.


