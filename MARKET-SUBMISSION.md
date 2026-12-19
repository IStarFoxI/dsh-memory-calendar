# DSH 市场提交（最短路径）

目标：向 `awesome-dsh-plugin/awesome-dsh-plugin` 提交一个 YAML 文件。

## 直接点这个链接

```text
https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/new/main/data/plugins/IStarFoxI__dsh-memory-calendar.yml
```

如果 GitHub 打不开，用手机/其他网络打开同一个链接。

## 粘贴内容

```yaml
url: https://github.com/IStarFoxI/dsh-memory-calendar
name: IStarFoxI/dsh-memory-calendar
category: memory
description:
  en: 'Local-first long-term memory for DeepSeek Harness: text packages, on-demand recall, raw event citation, multiple brains and workspace boundaries.'
  zh: '本地优先的 DSH 长期记忆插件：文本包、按需检索、可回原始事件、多大脑与工作区边界。'
```

## 然后点

1. 页面底部 **Commit changes**（或 **Propose new file**）；
2. 如果提示 fork，点 **Fork this repository**；
3. 下一步选 **Create pull request**；
4. 标题用：

```text
Add dsh-memory-calendar: local-first long-term memory for DSH
```

5. 描述可以留空，或写：

```text
Add dsh-memory-calendar to the community catalog.
Repo: https://github.com/IStarFoxI/dsh-memory-calendar
npm: dsh-memory-calendar
Category: Memory
License: MIT
```

## 提交前确认

我们的仓库根目录必须有 `package.json`，且声明：

```json
"dsh": {
  "bundle": {
    "patch": "./dsh-bundle/cordis.patch.yml"
  }
}
```

当前已有；但要先 push 本地提交，GitHub 上的默认分支才是最新。

## 收录后

- awesome-dsh-plugin 合并；
- CI 每日刷新；
- dsh-market 里就能搜到 `dsh-memory-calendar`；
- 用户可一键安装。
