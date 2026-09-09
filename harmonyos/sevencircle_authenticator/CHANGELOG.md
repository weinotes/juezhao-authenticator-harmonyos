# Changelog

## [1.1.0] - 2026-09-10

### 变更

- **破坏性 · 品牌**：更名为 **7X Circle 验证器 / 7X Circle Authenticator**，对齐俱乐部定稿主域 `7xcircle.com`。
- **破坏性 · 身份**：`bundleName` 改为 `com.sevencircle.authenticator`，HUKS 密钥别名改为
  `sevencircle_authenticator_aes_key`，工程目录改为 `harmonyos/sevencircle_authenticator`。
  HUKS 密钥按包名隔离，**已装旧版的设备无法再解密已存密钥**，需重新录入。
  域名段以数字开头不是合法包名，故 `7xcircle` 取 `sevencircle`。
- 应用图标替换为 7X Circle 标识（旧标为拼音首字母 monogram，与新品牌无关）。
- 版本号统一：`app.json5`、`build-profile.json5`、两级 `oh-package.json5` 与文档表格
  此前分别停在不同值，现统一为 `1.1.0` / `versionCode 2`。

### 修复

- `docs/APP_DESCRIPTION.md` 版本历史将首发年份误写为 2024，实际首发为 2026-06-19。
- README 指引用户「从 Releases 下载 HAP」，但 v1.0.0 Release **附件数为 0**；
  现明确标注当前无可下载产物，并指向自行编译。

### 新增

- CI 增加旧品牌零残留门禁（替换原先只检查旧域名与公司名的两条弱检查）。

## [1.0.0] - 2026-06-19

### 新增

- 离线 TOTP 验证码生成（RFC 6238）
- 二维码扫描添加账号（ScanKit）
- 手动输入密钥
- HUKS 加密存储密钥
- SQLite 本地数据库（relationalStore）
- 30 秒自动刷新计时器
- 账号管理（删除）
- HarmonyOS NEXT API 12 支持

### 未来路线图

- 指纹/面容锁定
- 备份与导出（加密文件）
- 响应式布局适配
- 应用图标资源
- 华为应用市场上架
