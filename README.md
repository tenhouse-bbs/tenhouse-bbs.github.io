# 天河论坛

扁平风格的轻量论坛，纯静态单文件。

## 访问

https://tenhouse-bbs.github.io

## 状态

**前端 + 真实 GitHub 身份验证已上线，帖子数据仍然只存在本机浏览器。**

- 登录：用 GitHub 令牌向 `api.github.com/user` 验证，拿到真实头像 / 用户名
  - 登录流程：GitHub Settings → 生成 `read:user` 令牌 → 粘贴到登录框 → 验证
  - 令牌只存在自己浏览器的 localStorage，退出登录即清除
- 帖子 / 回复 / 附件：存 localStorage（换设备看不到，多人还不能互通）

## 已实现

- 扁平风界面：零圆角、零阴影、零毛玻璃
- 板块：随便聊聊 / 我的世界（基岩版·Java版·网易版·模组专区）/ 游戏专区 / 程序开发 / 求帮助
- 发帖、回复、搜索、排序、点赞、置顶、编辑、删除
- 附件上传 + 审核 bot（拦安装包、拦改后缀的 APK）
- 两级审核：bot 先过，管理员在审核台复核
- GitHub 真登录（README 所属组织 tenhouse-bbs）
- 管理员徽标、风控限流
- 全屏更新日志（v0.6）

## 下一步

帖子数据接云端（GitHub Issues 或 Cloudflare Workers + D1），实现多人互通。
