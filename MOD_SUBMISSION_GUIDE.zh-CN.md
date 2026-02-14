# Zen Mod 提交规范与发布说明

这份文档是给作者用的，目标是两件事：

- 按 Zen 官方 `theme-store` 规范提交不被打回。
- 在官方审核通过前，先让别人可手动使用。

## 1. 官方提交最小文件结构

```text
named-container-tabs/
  chrome.css
  preferences.json
  readme.md
  image.png
```

说明：

- `chrome.css`：主题样式（不要包 `@-moz-document url-prefix('chrome://')` 外壳）。
- `preferences.json`：可选，但建议有，方便用户在 Mod 设置里改参数。
- `readme.md`：展示功能、安装方式、注意事项。
- `image.png`：预览图，必须是 `600x400` 的 PNG。

## 2. Issue 模板字段规范（官方机器人校验）

- `Name`：最多 25 字符，只允许字母/数字/空格。
- `Description`：简短描述（建议控制在 100 字符内）。
- `Homepage`：建议填你的仓库地址，必须 `https://`。
- `Image`：必须是可公网访问的 PNG 链接，且分辨率为 `600x400`。
- `Theme Styles`：CSS 代码块。
- `Readme`：Markdown 代码块。
- `Preferences`：JSON 代码块（数组格式）。

## 3. Homepage 要不要填仓库地址

建议必须填。推荐格式：

```text
https://github.com/<your-user>/<your-repo>
```

原因：

- 方便官方审核看源码上下文。
- 后续更新、提 issue、版本追踪都更清晰。
- 用户能直接到仓库看文档和变更。

## 4. 让别人先用上（审核前）

把 `chrome.manual.css` 提供给用户，按下面步骤手动安装：

1. 打开 Zen 配置目录的 `chrome/` 文件夹。
2. 把 `chrome.manual.css` 内容复制到 `userChrome.css`。
3. 确认 `toolkit.legacyUserProfileCustomizations.stylesheets=true`。
4. 重启 Zen。
5. 按自己的 `usercontextid` 调整标签名字映射。

## 5. 如何查容器真实 usercontextid

不同人容器 ID 可能不同（例如从 6 开始），先查再配。

PowerShell 示例：

```powershell
$profile = "C:\Users\1\AppData\Roaming\zen\Profiles\ni14vvnl.Default (release)"
(Get-Content "$profile\containers.json" -Raw | ConvertFrom-Json).identities |
  Where-Object { $_.public } |
  Select-Object name, userContextId
```

## 6. 本项目当前官方提交链接

- Issue: `https://github.com/zen-browser/theme-store/issues/1907`
- PR: `https://github.com/zen-browser/theme-store/pull/1908`
- 实际效果图: `https://0x0.st/PaCl.png`
