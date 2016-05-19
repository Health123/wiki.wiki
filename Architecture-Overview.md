The Health123 system is configured for deployment on AWS, using AWS
HIPAA/BAA compliant services.

[[images/Health123-Topology-2016.png]]

## Tech Stack and Workflow

* DNS: AWS Route 53

* Load balancers: AWS ELB (TLS https)

* Provisioning and deployment automation: Ansible

* Version control: Git and Github (100% pull request, code review and sign off policy)

* Test automation: RSpec (Test coverage required with all PRs)

* Continuous integration: CircleCI (Build must go green to merge PR)

* Application servers: AWS EC2

* Application front end: Rails (TLS https)

* API front end: Sinatra (TLS https)

* Primary database: Postgresql (on AES-256 encrypted EBS volumes)

* Job Queues: Redis (Resque, moving to Qless)

* Durable storage: S3 (AES-256 encrypted objects)
