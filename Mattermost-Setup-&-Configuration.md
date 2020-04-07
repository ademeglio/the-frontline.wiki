## Resources
- [Mattermost Documentation](https://docs.mattermost.com/guides/administrator.html)

## What is needed?
- Mattermost Server. _We are currently using Enterprise configured as Team Edition
- Mattermost DB. Instance of MySQL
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

## Configure Reverse Proxy

