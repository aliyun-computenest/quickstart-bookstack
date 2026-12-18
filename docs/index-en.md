# BookStack Community Edition on Compute Nest

## Overview

BookStack is an open-source team documentation and knowledge-base system. Content is organised in a fixed hierarchy — Shelf → Book → Chapter → Page — and it ships with WYSIWYG and Markdown editors, full-text search, user and role management, and image/attachment uploads. This Compute Nest service runs on a single ECS instance whose image already contains the Docker runtime, and consists of two containers: `linuxserver/bookstack` (version v26.09.3 in this deployment) and `mysql:8.0` (database). The database is only reachable between containers and exposes no external port.

The service is authenticated. The entry point is port 8080 on the instance's public IP, and you sign in with the **admin login email** and **admin login password** provided at deployment. The `admin@admin.com` account built into the image is replaced by your account, so no public default credential exists.

## Billing

Deploying this service template itself is free. When you create a service instance you pay for:

- ECS instance type (the template does not restrict instance families; 4 vCPU / 8 GiB or larger recommended)
- System disk (fixed 200 GiB ESSD)
- Public bandwidth (fixed 5 Mbps)

Both pay-as-you-go and subscription billing are supported, and the estimated cost is shown before deployment.

## Required RAM permissions

A RAM user needs the following policies before creating a service instance.

| Policy name | Description |
| --- | --- |
| AliyunECSFullAccess | Manage ECS |
| AliyunVPCFullAccess | Manage VPC |
| AliyunROSFullAccess | Manage Resource Orchestration Service |
| AliyunComputeNestUserFullAccess | Manage Compute Nest consumer-side resources |

## Deployment

1. Open the service instance creation page, select the region and zone, and provide the instance type, instance password, admin login email and admin login password. You can create a new VPC or reuse an existing VPC and vSwitch.

   [Deploy link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e6fbabd818c3418b8c1a)

   ![Create instance](create-instance.png)

2. Review the price and click **Create**.

3. When the instance is deployed, the **Outputs** section shows `bookstack_8080_url`.

   ![Instance details](service-detail.png)

4. Open `http://<public-ip>:8080` in a browser and sign in with the admin email and password to create your first shelf.

   ![BookStack UI](app.png)

## First use

### 1. Build the content hierarchy

The hierarchy is always Shelf → Book → Chapter → Page. The smallest useful structure is one book with a few pages: create a book under Books, then add chapters and pages inside it.

### 2. Two editors

When creating or editing a page you can switch between the WYSIWYG and Markdown editors. Both write to the same page content, so pick whichever the team prefers.

### 3. Members and permissions

Invite members under Administration → Users, and control who can view or edit through Roles. Shelves and books also have their own visibility settings, which is how teams separate internal notes from published docs.

### 4. Enable the REST API

Generate a token under Administration → API Tokens, then call `http://<public-ip>:8080/api/...`. Requests without a token return 401, which is expected.

### 5. Back up data

| Content | Location |
| --- | --- |
| Config, attachments, images, themes | `/opt/bookstack/config` on the instance |
| Database | `/opt/bookstack/mysql` on the instance |

Recreating the containers keeps both directories, but releasing the instance deletes them, so back up regularly.

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| VpcOption | NewVPC or ExistingVPC | NewVPC |
| VpcCidrBlock | CIDR of the new VPC | 192.168.0.0/16 |
| VSwitchCidrBlock | CIDR of the new vSwitch | 192.168.1.0/24 |
| EcsInstanceType | ECS instance type (no instance family restriction) | none |
| InstancePassword | ECS login password | none |
| PayType | PostPaid or PrePaid | PostPaid |
| PayPeriodUnit / PayPeriod | Billing cycle unit and length | Month / 1 |
| ZoneId | Availability zone | none |
| VpcId / VSwitchId | Existing VPC and vSwitch (ExistingVPC only) | empty |
| AdminEmail | BookStack admin login email, must be a valid address | admin@bookstack.io |
| AdminPassword | BookStack admin password, 8–30 characters | none |

## Outputs

| Output | Description |
| --- | --- |
| bookstack_8080_url | BookStack URL (port 8080) |
| QuickStartGuide | Sign in with the admin email and password set at deployment |
| SecurityNotice | Notes that the built-in default admin was replaced by your account |
| DataDirectory | Locations of the config/attachment directory and the MySQL data directory |

## Security notes

- The admin account is the email and password you set at deployment; the deployment script runs `bookstack:create-admin` to replace the image's built-in `admin@admin.com`.
- The application handles sessions and CSRF checks, so unauthenticated requests to the back office redirect to the login page, and API calls without a token return 401.
- `http://<public-ip>:8080/status` reports database / cache / session status and can be used for monitoring.
- The database account and `APP_KEY` are generated randomly during deployment and written into configuration on the instance; no plaintext credentials appear in the template or this document.
- The service is exposed on port 8080 of the public IP (the container listens on 80). Use a strong password and restrict the source IP range in the security group when access is not needed; for HTTPS, configure a reverse proxy and certificate on the instance.
- Releasing the instance deletes the documents and the database, so back up `/opt/bookstack/config` and `/opt/bookstack/mysql` first.

## FAQ

**The login page rejects my credentials.**
Sign in with the admin email and password entered at deployment, not with the ECS instance password. If they are lost, sign in to the instance over SSH and create a new admin with the `bookstack:create-admin` command inside the container, as described in the official documentation.

**Attachment or image upload fails.**
Uploads are written to `/opt/bookstack/config` on the instance, so check that the system disk (fixed 200 GiB ESSD) still has free space.

**The page does not load.**
Confirm the service instance shows **Deployed**, then open `http://<public-ip>:8080/status` to check the container and database, and verify that the security group allows port 8080.
