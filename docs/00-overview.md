# PXB 便携式二进制与多架构镜像构建总览

> 本文是项目详细文档的入口：记录 `lpx0312/xtrabackup-binary` 项目如何用容器化方式编译 Percona XtraBackup，
> 产出**自带运行时依赖、跨发行版可移植**的二进制 tarball，以及多架构 Docker 镜像。
>
> - 仓库：<https://github.com/lpx0312/xtrabackup-binary>
> - 配套文档：[可移植二进制打包原理](01-portable-binary.md)、[版本差异与编译补丁](02-version-matrix.md)、[脚本与清单附录](09-scripts-appendix.md)
> - 整理日期：2026-12-02

---

## 1. 为什么需要这个项目

Percona 官方发布的二进制 tarball 会依赖目标机上的系统库（`libssl`、`libcrypto`、`libaio`、`procps` 等）。
在 CentOS 7 / Kylin V10 / Rocky 8 等不同发行版之间，这些库的版本和 soname 经常对不上，表现为：

- `ldd` 出现 `not found`
- 启动时报 `libssl.so.10: cannot open shared object file`
- 编译机上有库、目标机没有，或版本不兼容

本项目的做法：**在目标最低 glibc 环境里编译，再用 patchelf 把第三方库收进 `lib/private`，
并把 RPATH / NEEDED / SONAME 改成自包含形式**。产物解压即用，不依赖系统装 `openssl-devel` 等包。

---

## 2. 结论速览

| 问题 | 结论 |
|------|------|
| 产物是什么 | 便携式二进制 tarball + Docker 镜像 |
| 二进制怎么做到可移植 | 低版本 glibc 编译 + `lib/private` 自带第三方库 + RPATH 指向 `$ORIGIN` |
| 覆盖哪些 PXB 版本 | 8.4.0-6、8.0.35-36、2.4.29（README 支持列表） |
| 覆盖哪些 glibc | 2.17（CentOS 7）、2.28（Rocky 8） |
| 覆盖哪些架构 | amd64（x86_64）、arm64（aarch64） |
| 一共多少组合 | 每个 PXB 版本 2 glibc × 2 架构 = 4 个 tarball |
| 二进制兼容边界 | glibc ≥ 编译版本；低版本包兼容性最广（不确定就选 2.17） |
| CI 有几条流水线 | 3 条：基础镜像、二进制、发布镜像，各自独立触发 |
| 多架构怎么跑 | **原生 runner 并行**：amd64 用 `ubuntu-latest`，arm64 用 `ubuntu-24.04-arm` |
| Release 规则 | tag 为 `v<PXB_VERSION>`，一个 Release 累积该版本全部 4 个 tarball |
| 镜像 tag | 单架构 `<PXB>-glib<glib>-amd64/arm64`；多架构合并为 `<PXB>-glib<glib>` |
| 最关键的三个坑 | patchelf < 0.18 静默失败；NEEDED/SONAME/软链必须同时改；buildx `--output type=local` 在 GitHub runner 上会权限失败 |

---

## 3. 产物与版本矩阵

### 3.1 二进制 tarball

每个 tarball 的文件名同时带**架构**和 **glibc 版本**：

```
percona-xtrabackup-8.0.35-36-Linux-x86_64.glibc2.17.tar.gz      # amd64 + glibc 2.17
percona-xtrabackup-8.0.35-36-Linux-x86_64.glibc2.28.tar.gz      # amd64 + glibc 2.28
percona-xtrabackup-8.0.35-36-Linux-aarch64.glibc2.17.tar.gz     # arm64 + glibc 2.17
percona-xtrabackup-8.0.35-36-Linux-aarch64.glibc2.28.tar.gz     # arm64 + glibc 2.28
```

目录内部固定为 `percona-xtrabackup-<版本>/`，包含 `bin/`、`lib/`、`lib/plugin/`、`lib/private/` 等。

### 3.2 Docker 镜像

| tag | 含义 |
|-----|------|
| `xtrabackup:base-glib-2.17` / `base-glib-2.28` | 编译环境基础镜像（多架构） |
| `xtrabackup:<PXB>-glib<glib>-amd64` | 单架构发布镜像 |
| `xtrabackup:<PXB>-glib<glib>-arm64` | 单架构发布镜像 |
| `xtrabackup:<PXB>-glib<glib>` | 多架构合并 tag（`docker pull` 自动选架构） |

示例（ACR 完整地址）：

```text
registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28
registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28-amd64
registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28-arm64
```

---

## 4. 目录结构

```text
xtrabackup-binary/
├── base/                         # 基础镜像（编译环境，固定不变，可长期缓存）
│   ├── Dockerfile-glib2.17       # CentOS 7（glibc 2.17）
│   └── Dockerfile-glib2.28       # Rocky 8（glibc 2.28）
├── build/                        # 网络构建（CI 用：构建时 curl 下载源码）
│   ├── Dockerfile                #   ARG: BASE_IMG_URL + BASE_SYSTEM_VERSION + PXB_VERSION
│   ├── pxb-build-binary.sh       #   编译 + 打包脚本
│   ├── ci-build-binary.sh        #   CI: 编译并提取 tarball
│   └── ci-build-image.sh         #   CI: 用 tarball 打单架构镜像并推 ACR
├── build-offline/                # 离线构建（本地 COPY 源码，适合无网/内网）
│   ├── Dockerfile                #   ARG: BASE_IMAGE + PXB_TARBALL + BOOST_TARBALL
│   ├── pxb-build-binary.sh       #   与 build/ 内容逐字节一致（手动同步）
│   └── sources/download.sh       #   源码包下载脚本（二进制包不入库）
├── .github/workflows/            # 三条独立流水线
│   ├── build-base-image.yml
│   ├── build-binary.yml
│   └── build-image.yml
└── README.md / AGENTS.md         # 使用说明 / 构建 SOP 与踩坑记录
```

**关键设计**：

- `base/` 只装编译依赖 + patchelf（≥ 0.18），不含源码，可长期复用。
- `build/` 和 `build-offline/` 共用同一份 `pxb-build-binary.sh`，区别只在源码/boost 的获取方式。
- 二进制源码包、boost 包不入库，由 `download.sh` 按需下载。

---

## 5. 三条流水线

三条工作流**职责单一、完全独立触发**，但有前置依赖：

```text
build-base-image.yml          build-binary.yml              build-image.yml
 基础镜像（编译环境）          二进制 tarball                 发布镜像（Docker）
 ──────────────────           ──────────────────            ──────────────────
 build-amd64  (u-latest)  ─┐  compile-amd64  (u-latest)  ─┐ build-image-amd64 (u-latest)  ─┐
 build-arm64  (u-24.04-arm)┘  compile-arm64  (u-24.04-arm)┘ build-image-arm64 (u-24.04-arm)┘
        │                            │                            │
        ↓                            ↓                            ↓
   merge-manifest                release                  merge-manifest
   （合并多架构 tag）          （发 Release，挂 4 个 tarball）  （合并多架构 tag）
```

| 工作流 | 输入 | 产出 | 何时跑 |
|--------|------|------|--------|
| `build-base-image.yml` | `glib_version`、`architecture`、`zone` | ACR: `xtrabackup:base-glib-<glib>`（多架构） | 改了 `base/` 后 |
| `build-binary.yml` | `PXB_VERSION`、`glib_version`、`base_img_url`（可选） | GitHub Release `v<PXB>` + 两架构 tarball | 需要新二进制时 |
| `build-image.yml` | `PXB_VERSION`、`glib_version`、`architecture` | ACR: 单架构 + 多架构镜像 tag | 需要新镜像时 |

> 三条流水线都用**原生 runner**：amd64 → `ubuntu-latest`，arm64 → `ubuntu-24.04-arm`。
> 不使用 `matrix` + `runs-on: ${{ matrix.runner }}`，因为 GitHub 启动阶段无法可靠解析动态 runner label，
> 会触发 `startup_failure`；也不走 QEMU（PXB 8.0 arm64 用 QEMU 曾 6 小时超时，原生约 23 分钟）。

---

## 6. Release 与镜像 tag 规则

### 6.1 Release

- **版本以 PXB 为准**：tag 为 `v<PXB_VERSION>`，例如 `v8.0.35-36`、`v2.4.29`、`v8.4.0-6`。
- 同一 PXB 版本选不同 `glib_version` 多次触发，产物**累积到同一个 Release**。
- tarball 文件名含 `.glibc<ver>` + 架构后缀，不会冲突。
- 要凑齐全 4 个组合（2 glib × 2 架构），需用相同 `PXB_VERSION` 触发两次。

### 6.2 镜像

- 单架构 job 推带后缀 tag：`<PXB>-glib<glib>-amd64` / `-arm64`。
- `merge-manifest` job 用 `docker buildx imagetools create` 合并成不带后缀的多架构 tag。
- **不要用** `docker manifest create`：`buildx --push` 推的单架构镜像本身也是 manifest list，
  `docker manifest create` 不接受 manifest list 作为输入（报 "is a manifest list"）。

---

## 7. 使用二进制（下载即用）

已发布的二进制在仓库 Releases 页面。按目标机的 **CPU 架构 + glibc 版本**选包：

```bash
uname -m           # x86_64 = amd64，aarch64 = arm64
ldd --version      # 看 glibc 版本（第一行末尾）
```

安装（以 glibc2.28 + x86_64 为例）：

```bash
# 1. 解压并固定目录名（避免版本号路径）
tar -xzf percona-xtrabackup-8.0.35-36-Linux-x86_64.glibc2.28.tar.gz -C /usr/local/
mv /usr/local/percona-xtrabackup-* /usr/local/xtrabackup

# 2. 加入 PATH（永久生效）
echo 'export PATH=/usr/local/xtrabackup/bin:$PATH' >> /etc/profile
source /etc/profile

# 3. 检查动态链接库（应无 not found 输出）
ldd /usr/local/xtrabackup/bin/xtrabackup | grep "not found"

# 4. 测试
xtrabackup --version
```

无需安装任何系统依赖：ssl / crypto / libaio / procps 等已打包进 `lib/private`，通过 RPATH 自动加载。

---

## 8. 使用 Docker 镜像

```bash
docker pull registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28

docker run --rm registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28 --version
```

镜像 `ENTRYPOINT` 是 `xtrabackup`，可直接传参。备份示例：

```bash
docker run --rm \
  -v /data:/data \
  registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28 \
  --backup --target-dir=/data/backup
```

---

## 9. 触发流水线

在仓库 **Actions** 页面选对应工作流 → `Run workflow` → 填参数；或用 `gh`：

```bash
# 1. 基础镜像（zone 留空 = 官方源；zone=cn = 南大镜像）
gh workflow run build-base-image.yml \
  -f glib_version=2.28 \
  -f architecture=all \
  -f zone=cn

# 2. 二进制（可选 -f base_img_url=... 指定 ACR 前缀）
gh workflow run build-binary.yml \
  -f PXB_VERSION=8.0.35-36 \
  -f glib_version=2.28

# 3. 发布镜像
gh workflow run build-image.yml \
  -f PXB_VERSION=8.0.35-36 \
  -f glib_version=2.28 \
  -f architecture=all
```

典型从零到镜像：

```text
1. base    glib=2.28, arch=all, zone=cn  → base-glib-2.28 推 ACR
2. binary  PXB=8.0.35-36, glib=2.28      → Release v8.0.35-36 追加 tarball
3. image   PXB=8.0.35-36, glib=2.28, all → xtrabackup:8.0.35-36-glib2.28
```

完整参数、`gh run watch` 排障命令见 [脚本与清单附录](09-scripts-appendix.md) A 节。

---

## 10. 本地构建

不走 CI 也可以本地构建。离线版 `build-offline/` 适合无网/内网环境：

```bash
# 基础镜像
cd base
docker build -f Dockerfile-glib2.28 -t xtrabackup:base-glib-2.28 .

# 二进制（先准备 build-offline/sources/ 下的源码包）
cd ../build-offline
docker build -f Dockerfile \
    --build-arg BASE_IMAGE=xtrabackup:base-glib-2.28 \
    --build-arg PXB_TARBALL=percona-xtrabackup-8.0.35-36.tar.gz \
    --build-arg BOOST_TARBALL=boost_1_77_0.tar.bz2 \
    -t xtrabackup:8.0.35-36-glib2.28 .

# 提取产物
docker create --name tmp xtrabackup:8.0.35-36-glib2.28
docker cp tmp:/root/pxb-final.tar.gz .
docker rm tmp
```

完整本地构建与跨机验证命令见 [脚本与清单附录](09-scripts-appendix.md) D、C 节。

---

## 11. 设计原则与关键约束

1. **基础镜像固定、可缓存**：`base/` 只在依赖变化时重建；平时直接用 ACR 上的 tag。
2. **编译环境决定兼容下限**：glibc 2.17 镜像编出的包能在 ≥ 2.17 的系统运行；2.28 包需要 ≥ 2.28。
3. **二进制与镜像解耦**：`build-binary` 只发 Release；`build-image` 可从任意已发布 Release 重打镜像。
4. **原生 runner 保证 `--load` 可用**：镜像架构与 runner 一致，才能用 `docker create` + `docker cp` 提取产物。
5. **改脚本要同步两份**：`build/pxb-build-binary.sh` 与 `build-offline/pxb-build-binary.sh` 必须逐字节一致。
6. **版本差异显式处理**：PXB 2.4 的 boost/prctl、PXB 8.4 的 OpenSSL 1.1.1 都通过条件分支适配，
   不做一刀切。

---

## 12. 相关文档与外部链接

- [可移植二进制打包原理](01-portable-binary.md) —— `lib/private`、RPATH、NEEDED/SONAME 的原理
- [版本差异与编译补丁](02-version-matrix.md) —— boost、prctl、OpenSSL 1.1.1 的版本适配
- [脚本与清单附录](09-scripts-appendix.md) —— 所有实跑命令、脚本片段、排障命令的唯一出处

外部参考：

- 项目仓库：<https://github.com/lpx0312/xtrabackup-binary>
- PXB 源码：<https://github.com/percona/percona-xtrabackup>
- 官方下载中心：<https://www.percona.com/downloads/>
- 官方软件包仓库：<https://repo.percona.com/>
- 官方文档：<https://docs.percona.com/percona-xtrabackup/>
- 打包脚本蓝本：<https://github.com/percona/percona-xtradb-cluster/blob/8.0/build-ps/build-binary.sh>
