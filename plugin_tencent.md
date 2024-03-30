# 腾讯云 | TencentCloud

## 需要的权限 | Permission Requirement

为了操纵腾讯云中的资产，根据要部署到的服务的不同，需要一些权限。为了您的账户安全，强烈建议使用 [CAM](https://cloud.tencent.com/document/product/598/37140) 创建子账户并设置最小权限集合/权限边界，然后创建 AccessId 与 AccessKey 配置到本程序。

To manipulate your AWS assets, the account used in cert-deployer needs some permissions based on the asset type you want to deploy to. For security reasons, it is highly recommended to create subusers using [CAM](https://cloud.tencent.com/document/product/598/37140) instead of using the root account.

| 服务类型 \| Service | 需要的权限 \| Permissions Required |
| ------------------- | ---------------------------------- |
| CDN \| 内容分发网络 | `QcloudCDNFullAccess`              |
