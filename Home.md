# Install
## AWS

Create a new user in IAM, saving the Access Key ID and Secret Access Key.  Grant that user AmazonVPCFullAccess and AmazonEC2FullAccess.

Create a new VPC using the VPC Wizard

Create a new security group with global access to ssh, http and https

Create a new ssh key pair.

Create a new Ubuntu 14.04 server in the new VPC with the security group and accessible using the new key, recommend using a m3.medium.

Login to the server with the new key and run:

````
wget https://raw.githubusercontent.com/uhost/uhostserver/master/installserver.sh
sudo bash ./installserver.sh -n <site name>
````

example

````
sudo bash ./installserver.sh -n localtest.getuhost.org
````

# Configure
## AWS

Create a new user in IAM with a new Access Key and Secret Key.  Requires full access to EC2 and Route53.

Login to the server

Edit /srv/uhostappserver/current/config/local.json

````
{
  "Chef": {
    "chef_server_url": "https://chef.localtest.getuhost.org",
    "validationpem": "chef/.chef/uhostadmin.pem"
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

## Add site name to your DNS

Add 
````
<site name>.domainname A <ip address>
chef.<site name>.domainname CNAME <site name>.domainname
````

Verify its running at:

````
https://<site name>.domainname
https://chef.<site name>.domainname
````

## Create an account

````
curl -k -X POST -d '{"username": "mark", "password": "admin", "firstname": "Mark", "lastname": "Allen", "email": "mark@markcallen.com"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/api/account
````

## Create a project

````
curl -k -u mark:admin -X POST -d '{"name": "project1"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/api/project
````

## Create a service

````
curl -k -u mark:admin -X POST -d '{"name": "service1", "role": "helios"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/api/service
````

## Create a platform

````
curl -k -u mark:admin -X POST -d '{"name": "platform1", "provider": "aws"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/api/platform
````

## Create a platform service

````
curl -k -u mark:admin -X POST -d '{"name": "project1service1", "platformid": "'"$PLATFORM"'"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/api/project/${PROJECT}/service/${SERVICE}
````

## Create a server

````
curl -k -u mark:admin -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/project/${PROJECT}/service/${SERVICE}/create
````

## Get the Status

````
curl -k -u mark:admin -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/project/${PROJECT}/service/${SERVICE}/status | python -mjson.tool
````

Get the PublicIpAddress or PrivateIpAddress and login with the key

## Destroy a server

````
curl -k -u mark:admin -H 'Accept: application/json' -H 'Content-type: application/json' https://localtest.getuhost.org/project/${PROJECT}/service/${SERVICE}/destroy
````

Note: You'll have to clean up the DNS record in route53
