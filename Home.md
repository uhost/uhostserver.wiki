# Install
## AWS
Create a new VPC using the VPC Wizard

Create a new security group with global access to ssh, http and https

Create a new ssh key.

Create a new Ubuntu 14.04 server in the new VPC with the security group and accessible using the new key, recommend using a m3.medium.

Login to the server with the new key and run:

wget https://raw.githubusercontent.com/uhost/uhostserver/master/installserver.sh

sudo bash ./installserver.sh -n <site name>

example

sudo bash ./installserver.sh -n localtest.getuhost.org

# Configure
## AWS

Login to the server

Edit /srv/uhostappserver/current/config/local.json

````
{
  "Chef": {
    "chef_server_url": "https://chef.localtest.getuhost.org"
  },

  "AWS": {
    "awsAccessKey": "AWS_ACCESS_KEY_ID",
    "awsSecretKey": "AWS_SECRET_ACCESS_KEY",
    "route53": {
      "domainname": "getuhost.org"
      "hostedzoneid": "AWS_ROUTE53_ZONEID"
    },
    "ec2": {
      "ImageId": "ami-67526757",
      "SecurityGroupIds": ["AWS_SECURITY_GROUP"],
      "SubnetId": "AWS_VPC_SUBNET",
      "KeyName": "AWS_KEY"
    }
  },

  "Email": {
    "senderaddress": "mark@markcallen.com"
  },

  "DNS": {
    "domainname": "getuhost.org"
  }
}
````

Restart uhostappserver

sudo restart uhostappserver

Verify its running at:

https://<site name>

## Create an account

````
curl -k -X POST -d '{"username": "mark", "password": "admin", "firstname": "Mark", "lastname": "Allen", "email": "mark@markcallen.com"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/api/account
````


