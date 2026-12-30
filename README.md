# Talha Hossain Sifat

**DevOps & Cloud Engineering** · AWS · Kubernetes · Terraform · Jenkins

I build deployment pipelines and test what happens when a release fails. My projects cover infrastructure on AWS, container delivery and the metrics and logs that help explain an outage.

## [LibraFlow](https://github.com/talhasifat/libraflow) · Library lending on Kubernetes

A reader borrows a book, the loan service records the transaction and RabbitMQ carries the notification event. Jenkins builds the services, records the image digests and deploys the same release through Helm to K3s.

In a [rollback drill](https://github.com/talhasifat/libraflow/blob/main/docs/07-recovery.md#recovery-tests), a frontend release failed verification. The deployment guard restored the previous version in **5 minutes 41 seconds**. All **3,556 HTTP probes** returned 200 during that test.

[Run locally](https://github.com/talhasifat/libraflow#quick-start) · [AWS infrastructure](https://github.com/talhasifat/libraflow/tree/main/infra/terraform/aws) · [Jenkins pipeline](https://github.com/talhasifat/libraflow/blob/main/Jenkinsfile) · [Release record](https://github.com/talhasifat/libraflow/blob/main/docs/09-release-declaration.md)

## Selected projects

| Project | What to explore |
| --- | --- |
| [OpsFlow](https://github.com/talhasifat/full-DevOps-mini-project) · Team Rigel | Follow an order management release from a Trivy scan through ECR to K3s. My work included Dockerfiles, Terraform and [CloudWatch alarms](https://github.com/talhasifat/full-DevOps-mini-project/blob/main/terraform/cloudwatch.tf). |
| [Grafana observability lab](https://github.com/talhasifat/grafana-dashboard) | Compare a rise in HTTP errors with an unreachable API using Prometheus, Grafana and an email alert. Explore Kubernetes logs with Alloy and Loki. |
| [Kubernetes labs](https://github.com/talhasifat/yaml-for-kubernetes) | Trace traffic from a Service to a Pod, then explore storage, scheduled jobs and access control across 18 manifests. |
| [Jenkins pipelines](https://github.com/talhasifat/react-job-portal-CICD-pipeline) | Compare frontend and backend builds, image tagging, security scans and deployment checks. |
| [Databricks lakehouse](https://github.com/talhasifat/Databricks_Medallion_Assignment) | Reconcile two million synthetic input rows across accepted, quarantined and duplicate records before reporting revenue. |

I also work with Python and JavaScript on an [Odoo school management add-on](https://github.com/talhasifat/odoo_project).
