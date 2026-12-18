# BookStack Deployment Guide on Compute Nest

## Overview

BookStack is an open-source team documentation and knowledge-base system. Content is organised in a fixed hierarchy — Shelf → Book → Chapter → Page — and it ships with WYSIWYG and Markdown editors, full-text search, user and role management, and image/attachment uploads.

This Compute Nest service runs on a single ECS instance. The custom image already contains the Docker runtime, and the service consists of two containers: `linuxserver/bookstack` (version v26.09.3 in this deployment) and `mysql:8.0` (database). The database is only reachable between containers and exposes no external port.

The entry point is port 8080 on the instance's public IP. The service is authenticated with the **admin email** and **admin password** you provide at deployment time. The `admin@admin.com` account built into the image is replaced by your account, so no public default credential exists.

## Billing

Deploying this service template itself is free. When you create a service instance you pay for:

- ECS instance type (4 vCPU / 8 GiB or larger recommended)
- System disk (fixed 200 GiB ESSD)
- Public bandwidth (fixed 5 Mbps)

Both pay-as-you-go and subscription billing are supported, and the estimated cost is shown before deployment.

## RAM permissions

A RAM user needs the following policies before creating a service instance.

| Policy name | Description |
| --- | --- |
| AliyunECSFullAccess | Manage ECS |
| AliyunVPCFullAccess | Manage VPC |
| AliyunROSFullAccess | Manage Resource Orchestration Service |
| AliyunComputeNestUserFullAccess | Manage Compute Nest consumer-side resources |

## Deployment procedure

1. Open the service instance creation page, select the region and zone, and provide the instance type, instance password, admin login email and admin login password. You can create a new VPC or reuse an existing VPC and vSwitch.

   [Deploy link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e6fbabd818c3418b8c1a)

   ![Create service instance](create-instance.png)

   Required application parameters:

   | Parameter | Description |
   | --- | --- |
   | Admin login email | BookStack admin account, defaults to `admin@bookstack.io`; use your own address |
   | Admin login password | 8–30 characters, used as-is after deployment |

2. Review the cost breakdown, click **Next: Confirm Order**, accept the terms and click **Create Now**.

3. Wait until the instance reaches **Deployed**, then read `bookstack_8080_url` in the **Outputs** section of the instance detail page.

   ![Instance detail](instance-detail.png)

4. Open `http://<public-ip>:8080` in a browser and sign in with the admin email and password to create your first shelf.

   ![BookStack UI](app.png)

## After deployment

### 1. Build the content hierarchy

The hierarchy is always Shelf → Book → Chapter → Page. The smallest useful structure is one book with a few pages: create a book under Books, then add chapters and pages inside it.

### 2. Two editors

When creating or editing a page you can switch between the WYSIWYG and Markdown editors. Both write to the same page content, so pick whichever the team prefers.

### 3. Users and permissions

Invite members under Administration → Users, and control who can view or edit through Roles. Shelves and books also have their own visibility settings, which is how teams separate internal notes from published docs.

### 4. Health check and API

| Purpose | Address |
| --- | --- |
| Component health check | `http://<public-ip>:8080/status` (returns database / cache / session status) |
| REST API | `http://<public-ip>:8080/api/...` (generate a token under Administration → API Tokens) |

API requests without a token return 401, which is expected.

### 5. Data location and backup

| Content | Location |
| --- | --- |
| Config, attachments, images, themes | `/opt/bookstack/config` on the instance |
| Database | `/opt/bookstack/mysql` on the instance |

Recreating the containers keeps this data, but releasing the instance deletes it. Back up both directories regularly.

## Security notes

The service is reachable from the internet on port 8080 of the instance's public IP. Use a strong password and restrict the source IP range in the security group when access is not needed. For HTTPS, configure a reverse proxy and your own certificate on the instance.

## Cleanup

Delete the service instance in the Compute Nest console to release the ECS instance, disks, EIP and network resources. This also removes the documents and the database, so back up first.

## Support

- Repository: https://github.com/BookStackApp/BookStack
- Website: https://www.bookstackapp.com
- Issues: GitHub Issues
