# Install
## AWS

Install AWS CLI (http://docs.aws.amazon.com/cli/latest/userguide/installing.html)

Create a new user in IAM, saving the Access Key ID and Secret Access Key.  

Attach the following policies AmazonVPCFullAccess, AmazonEC2FullAccess, AmazonRoute53DomainsFullAccess and AmazonRoute53FullAccess.

Set environment variables for AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and AWS_DEFAULT_REGION.

Get your preferred ami of type hvm from http://cloud-images.ubuntu.com/locator/ec2/

Run the preinstall.sh script

````
wget https://raw.githubusercontent.com/uhost/uhostserver/master/preinstall.sh
./preinstall.sh -h <name> -n <cidr> -a <ami>
````

example
````
./preinstall.sh -h uhostserver-test -n 10.4.0.0/24 -a ami-27150617
````

Login to the server with the new key and run:

````
wget https://raw.githubusercontent.com/uhost/uhostserver/master/installserver.sh
sudo bash ./installserver.sh -n <site name> -o chef,api
````

example

````
sudo bash ./installserver.sh -n localtest.getuhost.org -o chef,api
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
      "domainname": "<your domain in route53>"
      "hostedzoneid": "AWS_ROUTE53_ZONEID"
    },
    "ec2": {
      "ImageId": "<ami>",
      "SecurityGroupIds": ["AWS_SECURITY_GROUP"],
      "SubnetId": "AWS_VPC_SUBNET",
      "KeyName": "AWS_KEY"
    }
  },

  "Email": {
    "senderaddress": "<your email address>"
  },

  "DNS": {
    "domainname": "<your domain in route53>"
  }
}
````

Restart uhostappserver

sudo restart uhostappserver

## Add site name to your DNS

Add 
````
<site name>.domainname A <ip address>
api.<site name>.domainname CNAME <site name>.domainname
chef.<site name>.domainname CNAME <site name>.domainname
````

Verify its running at:

````
https://<site name>.domainname
https://api.<site name>.domainname
https://chef.<site name>.domainname
````

## Configure Chef

Clone the starter uhost repo

````
git clone https://github.com/uhost/uhostrepo
````

Run setuprepo.sh

````
cd uhostrepo
./setuprepo.sh -h <chef site name> -k <path to keyfile>
````

Example
````
./setuprepo.sh -h chef.localtest.getuhost.org -k ../uhostserver/uhostserver-test.pem
````

Test

````
knife role list
````

Should return the uhost role.

Configure the uhost role

````
knife role edit uhost
````

Add the following default_attributes

````
  "default_attributes": {
    "aws": {
      "awsAccessKey": "AWS_ACCESS_KEY_ID",
      "awsSecretKey": "AWS_SECRET_ACCESS_KEY",
      "route53": {
        "hostedzoneid": "AWS_ROUTE53_ZONEID"
      }
    }
  },
````


## Create an account

````
curl -k -X POST -d '{"username": "mark", "password": "admin", "firstname": "Mark", "lastname": "Allen", "email": "mark@markcallen.com"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://api.localtest.getuhost.org/api/account
````

## Create a project

````
curl -k -u mark:admin -X POST -d '{"name": "devops"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://api.localtest.getuhost.org/api/project
````

## Create a service

````
curl -k -u mark:admin -X POST -d '{"name": "elkstack", "role": "uhostelkstack"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://api.localtest.getuhost.org/api/service
````

## Create a platform

````
curl -k -u mark:admin -X POST -d '{"name": "aws-us-west-2", "provider": "aws"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://api.localtest.getuhost.org/api/platform
````

## Create a project service for the platform

````
curl -k -u mark:admin -X POST -d '{"name": "project1service1", "platformid": "'"${PLATFORM}"'"}' -H 'Accept: application/json' -H 'Content-type: application/json' https://api.localtest.getuhost.org/api/project/${PROJECT}/service/${SERVICE}
````

## Create a server

````
curl -k -u mark:admin -H 'Accept: application/json' -H 'Content-type: application/json' https://api.localtest.getuhost.org/project/${PROJECT}/service/${SERVICE}/create
````

## Get the Status

````
curl -k -u mark:admin -H 'Accept: application/json' -H 'Content-type: application/json' https://api.localtest.getuhost.org/project/${PROJECT}/service/${SERVICE}/status | python -mjson.tool
````

Get the PublicIpAddress or PrivateIpAddress and login with the key

## Destroy a server

````
curl -k -u mark:admin -H 'Accept: application/json' -H 'Content-type: application/json' https://api.localtest.getuhost.org/project/${PROJECT}/service/${SERVICE}/destroy
````

Note: You'll have to clean up the DNS record in route53

#Chef
## Setup

Get the key for the uhostadmin user.


