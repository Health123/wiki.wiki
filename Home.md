Welcome to the Health123 wiki!

#### Health123 architecture
* [Overview](/Health123/wiki/wiki/Architecture-Overview)

#### Local dev setup
* [Dev Setup](/Health123/wiki/wiki/Dev-Setup)

#### Ansible setup for AWS deploys
* [Ansible Setup](/Health123/wiki/wiki/Ansible-Setup)

#### Ansible command line for AWS deploys
* [Using Ansible to manage deploys](/Health123/wiki/wiki/Ansible-Deployments)

#### Romulus API overview
* [API Overview](/Health123/wiki/wiki/API-Overview)
* [Health123 API Reference](https://api.health123.com/doc)

#### Encryption
* Database hosts are configured to use encrypted volumes. The encryption option on EBS volumes is provided by AWS, and the Health123 devops scripts are configured to use this EBS option.
* App, API, and database hosts are configured to negotiate a minimum of TLS-1.0 over the wire encryption.
* S3 stored objects, including database backups and patient data, are AES-256 encrypted.
* User passwords are stored as a salted bcrypt hash with cost factor of 10.

#### SSO
* [Auth0 Setup](/Health123/wiki/wiki/Auth0-SSO-Setup)
