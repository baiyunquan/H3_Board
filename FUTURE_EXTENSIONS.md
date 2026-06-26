# 后续扩展计划 — pbsbc01h3lite

本文档记录不纳入本次 GitHub Actions 基础 CI，但值得后续完善的扩展任务。

---

## 1. 🌐 WiFi (XR819) 扫描问题修复

**状态**: 驱动已加载，固件 XR_C01.08.52.58 正常，但 `iw wlan0 scan dump` 无返回结果

**可能原因**:
- DTS 中 XR819 中断配置（wl_host_wake GPIO PG10 电平有效性）需要核查
- Regulatory domain 未配置（`iw reg set CN` 或 `iw reg set US`）
- XR819 天线配置: `iw phy` 显示 "Available Antennas: TX 0 RX 0"，可能需要固件参数
- 信号强度不足或天线未连接

**排查方向**:
```bash
# 设置 regulatory domain
iw reg set CN
iw reg set US

# 检查中断
cat /proc/interrupt | grep xradio

# 检查 XR819 固件日志
dmesg | grep -i xradio

# 手动触发扫描
iw dev wlan0 scan
```

---

## 2. 🖥️ XFCE4 桌面纳入镜像构建

**当前**: `BUILD_DESKTOP=no`，镜像为 CLI 最小化版本

**扩展方式**: 在 `customize-image.sh` 中添加桌面安装逻辑，或通过 Armbian 的桌面构建系统

```bash
# 在 customize-image.sh 中
if [[ "$BUILD_DESKTOP" == "yes" ]]; then
    DEBIAN_FRONTEND=noninteractive apt-get install -y \
        xserver-xorg \
        xfce4 \
        xfce4-terminal \
        lightdm-gtk-greeter
fi
```

**注意**: Lima GPU 驱动已确认工作（DRI2 + sun4i-drm），XFCE4 桌面已验证可正常运行在 HDMI。

---

## 3. 🔄 自动触发策略

**当前**: 仅 `workflow_dispatch` 手动触发 + `push tags: ['v*']`

**可扩展的触发方式**:

```yaml
on:
  push:
    branches: [main]         # 推送到 main 自动构建
    paths:
      - 'userpatches/**'     # 仅 userpatches 变更时触发
  schedule:
    - cron: '0 0 1 * *'     # 每月 1 日自动构建（获取最新上游更新）
  release:
    types: [published]       # GitHub Release 发布时触发
```

---

## 4. 🔐 GPG 签名配置

**用途**: 对构建的镜像进行 GPG 签名，确保镜像完整性和来源可信

**步骤**:
```bash
# 1. 生成 GPG 密钥（本地）
gpg --full-generate-key

# 2. 导出私钥
gpg --armor --export-secret-key <key-id> | pbcopy

# 3. 添加到 GitHub Secrets
#    - ARMBIAN_PGP_KEY: 导出的私钥内容
#    - ARMBIAN_PGP_PASSWORD: 私钥密码

# 4. 在工作流中启用
# uses: ./build  # 或 armbian/build action
# with:
#   armbian_pgp_key: ${{ secrets.ARMBIAN_PGP_KEY }}
#   armbian_pgp_password: ${{ secrets.ARMBIAN_PGP_PASSWORD }}
```

---

## 5. 🧩 多架构/多发行版矩阵构建

**用途**: 同时编译多个目标平台或发行版

```yaml
jobs:
  matrix-build:
    strategy:
      matrix:
        board: [pbsbc01h3lite, orangepi-lite, nanopi-duo2]
        release: [jammy, noble, bookworm]
        kernel: [current, legacy, edge]
    steps:
      - uses: actions/checkout@v4
      - run: |
          ./compile.sh \
            BOARD=${{ matrix.board }} \
            RELEASE=${{ matrix.release }} \
            BRANCH=${{ matrix.kernel }}
```

**注意**: 矩阵构建会消耗大量 GitHub Actions 分钟数，建议配合 `workflow_dispatch` 按需使用。

---

## 6. 📦 自动部署到 Web/CDN

**用途**: 构建完成后自动将镜像上传到 HTTP 服务器或云存储，方便直接下载刷写

**方案 A — GitHub Releases**（当前已部分支持）:
- tag 触发自动创建 Release，镜像作为 Release Asset
- 用户可直接从 GitHub Releases 页面下载

**方案 B — 对象存储**:
```yaml
- name: Upload to S3
  uses: jakejarvis/s3-sync-action@master
  with:
    args: --acl public-read
  env:
    AWS_S3_BUCKET: ${{ secrets.AWS_S3_BUCKET }}
    AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
    AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

**方案 C — SFTP/SCP**:
```yaml
- name: Deploy via SCP
  uses: appleboy/scp-action@v0.1.7
  with:
    host: ${{ secrets.DEPLOY_HOST }}
    username: ${{ secrets.DEPLOY_USER }}
    key: ${{ secrets.DEPLOY_KEY }}
    source: "build/output/images/*"
    target: "/var/www/images/"
```

---

## 7. ⚡ 加速编译（ccache 缓存持久化）

**用途**: 跨工作流运行共享 ccache，缩短重复编译时间

```yaml
- name: Cache ccache
  uses: actions/cache@v4
  with:
    path: build/cache/ccache
    key: ${{ runner.os }}-ccache-${{ github.sha }}
    restore-keys: |
      ${{ runner.os }}-ccache-
```

**注意**: ccache 对内核编译加速显著（可达 50%+），但缓存体积可能很大（1-3GB）。

---

## 8. 🧪 自动刷写测试

**用途**: 构建后自动刷写到 SD 卡并通过 USB 串口验证启动

**方案**: 需要自托管 Runner（连接硬件），不适合 GitHub 托管 Runner
- 通过 `workflow_dispatch` 手动触发
- 使用自托管 runner + `dd` 刷写到 SD 卡
- 通过串口采集启动日志验证

---

## 优先级建议

| 优先级 | 任务 | 预估工作量 | 收益 |
|--------|------|-----------|------|
| P0 | 🌐 WiFi 修复 | 中 | 无线网络可用性 |
| P1 | 🖥️ XFCE4 桌面 | 低 | 桌面版镜像 |
| P1 | 🔄 自动触发 | 低 | 自动化程度提升 |
| P2 | 🔐 GPG 签名 | 低 | 安全性 |
| P2 | ⚡ ccache 缓存 | 中 | 编译速度 |
| P3 | 🧩 矩阵构建 | 高 | 多平台覆盖 |
| P3 | 📦 CDN 部署 | 中 | 分发便利性 |
| P4 | 🧪 自动测试 | 高 | 质量保障 |
