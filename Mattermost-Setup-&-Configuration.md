## Resources
- [Mattermost Documentation](https://docs.mattermost.com/guides/administrator.html)

## What is needed?
- Mattermost Server. _We are currently using Enterprise configured as Team Edition_
- Mattermost DB. Instance of MySQL or PostGreSQL
- Mattermost Push Notification Service. 
    - Resource: https://docs.mattermost.com/overview/faq.html#tpns
- Mattermost Client Applications
  - Andrioid, iOS, Windows, OSX
  - Web Client
- Proxy
    - Traefik 2.x? or NGINX
### Other
- Email Service
- Monitoring
- File Store
  - Local Storage
  - S3
### Important Configuration Notes
- [exclude message contents from push notifications](https://docs.mattermost.com/administration/config-settings.html#push-notification-contents) to comply with strict compliance policies, such as US HIPAA standards.



## Configure Server

## Configure Docker Environment
In our initial case, we are initially setting up Docker in [Swarm Mode](https://docs.docker.com/engine/swarm/). For high availability, it is recommend to set up a multiple node Swarm or use another orchestration system such as [Kubernetes](https://kubernetes.io/).

_We are going to assume you are familiar with Docker and Docker Swarm Mode. If you need to set one up, please take a look at the [Docker Documentation](https://docs.docker.com)._ 

### Create Networks
- _Resource: [docker network create](https://docs.docker.com/engine/reference/commandline/network_create/)_ 
 
Create the following bridge networks:
Network                                | Description
---------------------------------------|---------------------------------  
`docker network create traefik-public` | External facing networks 
`docker network create mattermost-db`  | Internal network App <> Database

### Create Volumes
- _Resource: [docker volume create](https://docs.docker.com/engine/reference/commandline/volume_create/)_  

Create the following volumes:  
Volume                                 | Description
---------------------------------------|--------------------------------------
`docker volume create traefik-certs`   | Store generated ssl certificates.  
`docker volume create traefik-configs` | Store Traefik configuration files.  
`docker volume create mattermost-db`   | Store Mattermost MySQL database files.
`docker volume create mattermost-data` | Store Mattermost data files  

After you create the `mattermost-data` volume, you will need to log into the server and add the following directories:  
`mkdir -p /var/lib/docker/volumes/mattermost-data/_data/{cert,config,data,logs,plugins}`

### Environment Variables
Variable          | Description
------------------|------------
HOST_TRAEFIK      | URL to reach Traefik's Dashboard.
CERT_RESOLVER_A   | Traefik Certificate Resolver #1.
USERNAME_PASSWORD | Username and Hashed Password for Traefik Basic Authentication.
 
## Configure Reverse Proxy

