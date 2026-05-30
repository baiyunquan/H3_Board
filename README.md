# H3_Board

该仓库用于维护 pbsbc01h3 板卡相关构建工作区，目标是：

- 根仓库只保留轻量、可审查、可协作的源码和配置。
- 大体积、可再下载的构建产物统一忽略，避免超过 GitHub 仓库体积限制。
- `build` 使用子模块方式管理，指向你的远程仓库。

## 目录说明

- `build/`：Armbian build 子模块（远程：`https://github.com/baiyunquan/build.git`，分支：`main`）
- `pbsbc01h3-build/`：独立仓库（不纳入根仓库提交）
- `cache/`：本地缓存（已忽略）

## 克隆方式

首次克隆（含子模块）：

```bash
git clone --recurse-submodules <your-root-repo-url>
cd H3_Board
```

已克隆后拉取子模块：

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

## 被忽略的大文件与获取方式

仓库中的大文件忽略策略与恢复方式见：`docs/IGNORED_ASSETS.md`

简要原则：

- 能通过脚本自动拉取/自动构建出来的内容，不进 Git。
- 镜像、编译中间件、工具链、下载缓存，一律忽略。
- 必要时通过构建脚本重新生成。

## build 子模块提交流程

在 `build` 里提交并推送后，再回到根仓库提交子模块指针：

```bash
cd build
git push origin main

cd ..
git add build .gitmodules
git commit -m "chore: bump build submodule"
git push
```

## pbsbc01h3-build 上传说明

`pbsbc01h3-build` 已按独立仓库方式准备，根仓库 `.gitignore` 已忽略该目录，避免主仓库体积膨胀。

独立上传命令：

```bash
cd pbsbc01h3-build
git push -u origin main
```

如果远程仓库还未创建，请先在 GitHub 创建后再执行 push。
