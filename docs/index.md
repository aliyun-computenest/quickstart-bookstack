# BookStack社区版计算巢部署文档

## 服务说明

BookStack 是一款开源的团队文档与知识库系统，按「书架 → 书籍 → 章节 → 页面」的层级组织内容，支持所见即所得编辑与 Markdown 写作、全文搜索、用户与角色权限管理，以及附件与图片上传。

## 服务实例部署流程

### 部署步骤

1. 单击[部署链接](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e6fbabd818c3418b8c1a)，进入服务实例部署界面，根据界面提示，填写参数完成部署。

   ![创建服务实例](create-instance.png)

2. 确认询价明细后点击 **下一步：确认订单**，同意服务协议并点击 **立即创建**。

3. 等待服务实例部署完成。部署完成后，在服务实例详情页的 **输出** 区域查看 `bookstack_8080_url` 访问地址。服务详情页信息如下：

   ![服务详情](service-detail.png)

4. 用浏览器打开 `http://<实例公网IP>:8080`，使用管理员登录邮箱与密码登录，即可创建第一个书架。

   ![BookStack 界面](app.png)

## 首次使用配置

### 1. 建立内容层级

BookStack 的固定层级是 Shelf → Book → Chapter → Page。最小可用结构是一本书加若干页面：先进入 Books 新建书籍，再在书里新建章节与页面。

### 2. 两种编辑器

新建或编辑页面时可切换 WYSIWYG（所见即所得）与 Markdown 编辑器，两者写入的是同一份页面内容，按团队习惯选一种即可。

### 3. 邀请成员与设置权限

在 Administration → Users 邀请成员，在 Roles 里按角色控制谁能看、谁能改；书架与书籍级别还能单独设置可见范围，用于区分内部资料与对外文档。

### 4. 启用 REST API

在 Administration → API Tokens 生成令牌后，调用 `http://<实例公网IP>:8080/api/...`。未携带令牌的 API 请求返回 401，属预期行为。

### 5. 数据备份

| 内容 | 位置 |
| --- | --- |
| 配置、附件、图片、主题 | 实例 `/opt/bookstack/config` |
| 数据库 | 实例 `/opt/bookstack/mysql` |

重建容器不会丢失这两个目录的数据，但释放实例会一并删除，请定期备份。

## 安全与使用说明

- 部署脚本会用 `bookstack:create-admin` 覆盖镜像内置的 `admin@admin.com`，实例不存在公开默认口令。
- 应用自带会话与 CSRF 校验，未登录访问后台会跳回登录页。
- 健康检查地址 `http://<实例公网IP>:8080/status` 返回 database / cache / session 三项状态，可用于监控。
- 数据库账号与 `APP_KEY` 在部署时随机生成并写入实例内配置，模板与文档中都不出现明文。
- 服务直接暴露在公网 IP 上，请使用强密码，不需要访问时在安全组中限制来源 IP；如需 HTTPS，可在实例上自行配置反向代理与证书。
