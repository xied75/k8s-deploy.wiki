## Jenkins jobs

### k8s-destroy

This job does not currently have any parameter. It assumes on the docker host (in this case the aws linux vm), there has been a success run of another jenkins job - k8s-deploy, and that run is already finished, but the container is still around, and named "k8s".

Destroy works by creating an empty file and copy into the container and start the container again, the container code will detect this signal and start to do k8s cluster destroy, once everything is teared down, the job will remove the container to leave an clean state for the next run of k8s-deploy.

This job does not care the parameters we specify when we run k8s-deploy.

### aws infrastructure

#### config files:

In the jenkins k8s-deploy we have this:
> docker run --name k8s -v /home/jenkins/.aws:/root/.aws

This is how we map aws credentials into the container, we can also map from different places for different aws credentials. Refer to here for how to make those files:
http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#cli-config-files

To quote aws doc we need these two files in the folder:
>~/.aws/credentials

>>[default]  
>>aws_access_key_id=AKIAIOSFODNN7EXAMPLE  
>>aws_secret_access_key=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY  

>~/.aws/config

>>[default]  
>>region=us-west-2  
>>output=json  

#### domain name:

The domain name that will be used for k8s cluster should be managed under aws route53 as a hosted zone, as specified here:
http://docs.aws.amazon.com/Route53/latest/DeveloperGuide/AboutHostedZones.html

#### ssh key pair:

The aws account need to have a ssh key pair already created, according to this doc: http://docs.aws.amazon.com/gettingstarted/latest/wah/getting-started-prereq.html#create-a-key-pair
This key will be deployed with all CoreOS VMs so that if the need comes we can ssh into each node. The name of the key is one of the parameter we specify when we call k8s-deploy.

