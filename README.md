# 天河论坛

扁平风格的轻量论坛，前端在 GitHub Pages，**后端直接用本仓库的 Issues**。

## 访问

https://tenhouse-bbs.github.io  ·  https://github.com/tenhouse-bbs/tenhouse-bbs.github.io/issues

## 后端怎么运转

| 论坛里的东西 | 存在 GitHub 哪 |
|---|---|
| 帖子 | 一个 Issue（标题 = 标题，正文 = 内容） |
| 回复 | Issue 下面的一条评论 |
| 板块 / 置顶 | 正文第一行的 `<!-- th-meta {...} -->` 注释 |

- 打开页面自动拉取：`GET /repos/.../issues` + `/issues/comments`
- 5 分钟内走本地缓存，省接口额度（匿名 60 次/小时，登录 5000 次/小时）
- 发帖 / 回复 / 编辑 / 删除 / 置顶：用你的 GitHub 令牌写回仓库

## 登录

- 弹出框里点「打开 GitHub 令牌页面」，勾好 `read:user` + `public_repo`
- 粘贴令牌 → 点「验证并登录」，向 `api.github.com/user` 验证身份
- 令牌只存自己浏览器的 localStorage，退出即清除

## 已知限制

- 云端版暂不支持附件上传（附件功能仍保留在本地模式）
- 点赞只在本机记

## 更新日志

见页面侧栏「更新日志 v0.7 →」。
