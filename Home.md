## Jenkins jobs

### k8s-destroy

This job does not currently have any parameter. It assumes on the docker host (in this case the aws linux vm), there has been a success run of another jenkins job - k8s-deploy, and that run is already finished, but the container is still around, and named "k8s".

Destroy works by creating an empty file and copy into the container and start the container again, the container code will detect this signal and start to do k8s cluster destroy, once everything is teared down, the job will remove the container to leave an clean state for the next run of k8s-deploy.

This job does not care the parameters we specify when we run k8s-deploy.

### aws infrastructure

In the jenkins k8s-deploy we have this:
> docker run --name k8s -v /home/jenkins/.aws:/root/.aws

This is how we map aws credentials into the container, we can also map from different places for different aws credentials. Refer to here for how to make those files:
http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#cli-config-files
