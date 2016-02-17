```
dong@dong-Ubuntu:~/github/k8s-deploy$ tree
.
├── aws
│   └── cleanup_aws.sh
├── deploy.sh
├── Dockerfile
├── k8s
│   ├── keycloak-rc.json
│   ├── keycloak-service.json
│   ├── nginx-rc.json
│   ├── nginx-service.json
│   ├── postgres-rc.json
│   ├── postgres-service.json
│   ├── sampleapp-service.json
│   └── xwiki-service.json
├── keycloak
│   ├── init-keycloak.sh
│   └── standalone.xml
├── nginx
│   ├── init-nginx.sh
│   ├── proxy_ssl.conf
│   └── proxy_ssl_partial.conf
├── README.md
└── template
    ├── aws
    │   ├── aws_route53_clusterip_upsert.json.tpl
    │   └── aws_route53_elb_nginx_upsert.json.tpl
    ├── cluster.yaml.tpl
    ├── k8s
    │   ├── sampleapp-rc.json.tpl
    │   └── xwiki-rc.json.tpl
    └── keycloak
        └── squonk-realm.json.tpl

8 directories, 23 files
```

#### deploy.sh

This is the entrypoint of Dockerfile. It will be called every time the container starts.

1. If it detects a file named __.k8s-deploy-destroy__, it will start destroy process.
2. Otherwise it will check has it been run before.
3. Otherwise it will start the deploy process.

Main steps in the deploy process:

1. use [kube-aws](https://coreos.com/kubernetes/docs/latest/kubernetes-on-aws.html) to deploy the k8s cluster.
2. call __aws cli__ to config route 53 domain record pointing to k8s cluster management node.
3. call __kubectl__ to deploy pods: _postgres_, _keycloak_
4. call ./keycloak/init-keycloak.sh to initialize keycloak
5. call __kubectl__ to deploy pods: _sampleapp_, _xwiki_, _nginx_
6. call __aws cli__ to config route 53 domain record pointing to aws ELB endpoint (80,443) which in turn mapped to nginx k8s service
7. call ./nginx/init-nginx.sh to initialize nginx, including calling [letsencrypt](https://github.com/letsencrypt/letsencrypt) to grab SSL certificate.

During the process it touches multiple template files and copy them with run time values to appropriate destination folders. 