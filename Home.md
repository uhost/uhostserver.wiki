# Install
## AWS

Install AWS CLI (http://docs.aws.amazon.com/cli/latest/userguide/installing.html)

Create a new user in IAM, saving the Access Key ID and Secret Access Key.  

Create two new roles one with AmazonVPCFullAccess and AmazonEC2FullAccess, the other with AmazonRoute53DomainsFullAccess and AmazonRoute53FullAccess.  Grant both these roles to the user.

Set environment variables for AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and AWS_DEFAULT_REGION.

Get your preferred ami of type hvm from http://cloud-images.ubuntu.com/locator/ec2/

Run the preinstall.sh script

````
wget https://raw.githubusercontent.com/uhost/uhostserver/master/preinstall.sh
./preinstall.sh -h <name> -n <cidr> -a <ami>
````

example
````
./preinstall.sh -h uhostserver-new -n 10.4.0.0/28 -a ami-afd5c09f
````

Login to the server with the new key and run:

````
wget https://raw.githubusercontent.com/uhost/uhostserver/master/installserver.sh
sudo bash ./installserver.sh -n <site name>
````

example

````
sudo bash ./installserver.sh -n localtest.getuhost.org
````

Add the new server to DNS.

# Configure
## AWS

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

#Chef
## Setup

Get the key for the uhostadmin user.


