# 熊猫手电筒 · 开通 Google Drive 备份

课堂链接 https://sistershareshare-alt.github.io/codex-game/panda/?classroom=demo
无需 Google 或 ChatGPT 账号即可打开。

## 站长首次配置

1. 在 [Google Cloud Console](https://console.cloud.google.com/) 创建或选取站点专用项目，然后启用 **Google Drive API**。
2. 在 **Google Auth Platform** 设置应用名称、支持邮箱及用户范围。选择 **External** 并处于测试模式时，在 **Audience → Test users** 中加入老师的 Google 邮箱。只供同一组织使用时，可在项目符合要求时选择 **Internal**。
3. 在 **Data Access** 申请 `openid`、`email` 和 `https://www.googleapis.com/auth/drive.file`。最后一项只允许应用访问经授权的相关文件。
4. 到 **Clients → Create client**，选 **Web application**。在 **Authorized JavaScript origins** 添加 `https://sistershareshare-alt.github.io`。这一栏只填网址来源，去掉 `/codex-game/panda/`。本流程使用 Google 浏览器 Token Model，不需要添加重定向网址。
5. 将公开 Client ID 填入同目录的 `drive-config.js`，提交到 `main`，等待 GitHub Pages 更新。不要提交 Client Secret。外部正式使用前，按 Google Console 的提示完成发布和必要的审核。

## 老师使用

打开制作器 https://sistershareshare-alt.github.io/codex-game/panda/ ，点 **连接 Google 账号**，同意 Drive 文件权限。首次登录会打开此账号的独立题库。若原来在这个网址以访客身份制作过题目，点 **复制此浏览器的访客题目**。若在之前的 Codex Sites 域名制作过题目，可下载旧站的本机 JSON，登录后从新站导入一次，之后点 **备份到 Google Drive**。

每次点击备份会在账号自己的 Drive 建立一个带日期的新版本，最多保留 20 份。达到上限时，可在自己的 Drive 删除不需要的旧文件。换电脑用同一账号连接，选择所需备份并恢复。检测到最新备份来自其他设备时，先恢复并检查合并结果，再建立新版本。访客课堂链接不加载授权服务。

应用只在浏览器当前会话持有 Google 访问令牌。换账号会切换本机题库，退出后返回访客题库。共同使用一台学校电脑时，离开前请退出账号。

## 上线后的真实账号验收

用两位老师各自的测试账号检查 Drive 文件可见性、换浏览器恢复、账号切换及权限拒绝。自动化测试使用模拟网络响应验证界面和备份流程，真实授权待配置 Client ID 后验收。
