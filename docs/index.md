# BookStack 计算巢部署文档

## 服务说明

BookStack 是一款开源的团队文档与知识库系统，按「书架 → 书籍 → 章节 → 页面」的层级组织内容，支持所见即所得编辑与 Markdown 写作、全文搜索、用户与角色权限管理，以及附件与图片上传。

本计算巢服务采用单机 ECS 部署，ECS 镜像内已预置 Docker 运行环境，服务由两个容器组成：`linuxserver/bookstack`（当前部署版本 v26.09.3）与 `mysql:8.0`（数据库）。数据库仅在容器间访问，不对外暴露端口。

访问入口为实例公网 IP 的 8080 端口。服务自带鉴权：使用部署时填写的**管理员邮箱**与**管理员密码**登录。镜像内置的默认账号 `admin@admin.com` 会被你的账号覆盖，不存在公开的默认口令。

## 计费说明

通过此服务模板构建服务不产生费用。用户部署服务实例时，资源费用主要涉及：

- ECS 实例规格（建议 4 vCPU、8 GiB 及以上）
- 系统盘容量（模板固定 200 GiB ESSD）
- 公网带宽（模板固定 5 Mbps）

计费方式支持按量付费和包年包月，预估费用会在部署前实时展示。

## RAM账号所需权限

若使用 RAM 用户创建服务实例，需要在创建服务实例前为该 RAM 用户添加相应权限。

| 权限策略名称 | 备注 |
| --- | --- |
| AliyunECSFullAccess | 管理云服务器 ECS 的权限 |
| AliyunVPCFullAccess | 管理专有网络 VPC 的权限 |
| AliyunROSFullAccess | 管理资源编排 ROS 的权限 |
| AliyunComputeNestUserFullAccess | 管理计算巢服务用户侧资源的权限 |

## 服务实例部署流程

### 部署步骤

1. 打开计算巢服务实例创建页面，选择部署地域与可用区，填写实例类型、实例密码、管理员登录邮箱与管理员登录密码。网络可选择新建 VPC，也可以选择已有的 VPC 与交换机。

   [部署链接](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e6fbabd818c3418b8c1a)

   ![创建服务实例](create-instance.png)

   必填的应用参数：

   | 参数 | 说明 |
   | --- | --- |
   | 管理员登录邮箱 | BookStack 管理员账号，默认 `admin@bookstack.io`，建议改成自己的邮箱 |
   | 管理员登录密码 | 8–30 位，部署后即为该值 |

2. 确认询价明细后点击 **下一步：确认订单**，同意服务协议并点击 **立即创建**。

3. 等待服务实例部署完成。部署完成后，在服务实例详情页的 **输出** 区域查看 `bookstack_8080_url` 访问地址。

   ![服务实例详情](instance-detail.png)

4. 用浏览器打开访问地址（`http://<实例公网IP>:8080`），使用管理员邮箱与密码登录，即可创建第一个书架。

   ![BookStack 界面](app.png)

## 首次使用说明

### 1. 建立内容层级

BookStack 的固定层级是 Shelf → Book → Chapter → Page。最小可用结构是一本书加若干页面：先进入 Books 新建书籍，再在书里新建章节与页面。

### 2. 两种编辑器

新建或编辑页面时可切换 WYSIWYG（所见即所得）与 Markdown 编辑器，两者写入的是同一份页面内容，按团队习惯选一种即可。

### 3. 权限与用户

在 Administration → Users 邀请成员，在 Roles 里按角色控制谁能看、谁能改；书架与书籍级别还能单独设置可见范围，用于区分内部资料与对外文档。

### 4. 健康检查与 API

| 用途 | 地址 |
| --- | --- |
| 组件健康检查 | `http://<实例公网IP>:8080/status`（返回 database / cache / session 状态） |
| REST API | `http://<实例公网IP>:8080/api/...`（需在 Administration → API Tokens 生成令牌） |

未携带令牌的 API 请求返回 401，属预期行为。

### 5. 数据位置与备份

| 内容 | 位置 |
| --- | --- |
| 配置、附件、图片、主题 | 实例 `/opt/bookstack/config` |
| 数据库 | 实例 `/opt/bookstack/mysql` |

重建容器不会丢失这些数据，但释放实例会一并删除，请定期备份这两个目录。

## 安全提示

服务通过实例公网 IP 的 8080 端口对外暴露，请务必使用强密码，并在不需要访问时通过安全组限制来源 IP。若需 HTTPS，可在实例上自行配置反向代理与证书。

## 卸载与清理

不再使用时，在计算巢控制台删除服务实例即可释放 ECS、云盘、EIP 与网络资源。删除实例会同时删除文档数据与数据库，请提前备份。

## 技术支持

- 官方仓库：https://github.com/BookStackApp/BookStack
- 官方网站：https://www.bookstackapp.com
- 问题反馈：GitHub Issues
