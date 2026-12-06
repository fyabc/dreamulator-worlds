# Dreamulator Worlds

Dreamulator 的自设世界数据仓库，与软件代码库分离管理。

## 内容

```text
nacrea/                  Nacrea 世界：输入、设计笔记、分支
earth/branches/          Earth 的自设分支
```

这里只保存作者输入、设计资料和分支声明。以下派生数据由 Dreamulator 构建生成，不入库：

- `maps/`
- `canvases/`
- `packs/`
- `simulations/`
- `layers/*/derived/`
- `branches/*/layers/*/derived/`
- `build_profile.json`

## 使用

在 Dreamulator 软件仓库中，把本仓库作为数据目录：

```bash
uv run dreamulator build nacrea --data-dir <本仓库路径>
uv run dreamulator serve --data-dir <本仓库路径>
```

Earth 根世界是 Dreamulator 软件仓库中的真实观测参照；本仓库的 `earth/branches/`
是该根世界上的自设分支。使用 Earth 分支时，把对应分支目录放入或叠加到
`<data-dir>/earth/branches/`，根世界本身不在这里重复保存。

## 同步

本仓库是独立 Git 仓库，服务器和本机都通过普通 `git fetch/pull` 同步。派生地图和缓存
不提交；重新构建即可恢复。
