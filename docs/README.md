# 项目文档索引

本目录是 `xtrabackup-binary` 的详细文档，面向**使用、原理和维护**。
根目录 `README.md` 负责快速上手，`AGENTS.md` 负责开发/运维 SOP 与踩坑记录；
本目录负责"为什么这么做"和可复制的操作细节。

## 文档列表

| 文档 | 内容 | 适合谁看 |
|------|------|----------|
| [00 - 总览](00-overview.md) | 产物矩阵、目录结构、三条流水线、Release/镜像 tag 规则、二进制与镜像使用方法 | 第一次接触项目的人 |
| [01 - 可移植二进制打包原理](01-portable-binary.md) | patchelf、RPATH vs RUNPATH、NEEDED/SONAME/软链三件套、`lib/private` 收集逻辑、验证方法 | 需要理解或修改打包脚本的人 |
| [02 - 版本差异与编译补丁](02-version-matrix.md) | PXB 2.4 / 8.0 / 8.4 的 boost、prctl、OpenSSL 1.1.1 差异与检查清单 | 新增/升级 PXB 版本的人 |
| [09 - 脚本与清单附录](09-scripts-appendix.md) | 流水线命令、prctl/OpenSSL/cmake 片段、打包函数原文、本地构建、排障、tag 速查 | 需要直接复制命令或排查 CI 的人 |

## 文档分工

```text
README.md                 快速上手：下载、安装、跑镜像
docs/00-overview.md       项目全貌与使用手册
docs/01-portable-binary.md 打包原理（为什么能跨发行版）
docs/02-version-matrix.md 版本差异（为什么 2.4/8.4 要特殊处理）
docs/09-scripts-appendix.md 命令与脚本的唯一出处
AGENTS.md                 开发/运维 SOP、容器化构建、踩坑记录
```

## 过程架构图

```mermaid
flowchart TB
    subgraph BASE["编译环境（base/）"]
        B17["CentOS 7<br/>glibc 2.17"]
        B28["Rocky 8<br/>glibc 2.28"]
    end

    B17 --> BI["xtrabackup:base-glib-2.17<br/>（ACR 多架构）"]
    B28 --> BI28["xtrabackup:base-glib-2.28<br/>（ACR 多架构）"]

    BI --> BB["build-binary.yml<br/>编译 + 打包"]
    BI28 --> BB

    BB --> T["便携 tarball<br/>lib/private + RPATH"]
    BB --> R["GitHub Release vPXB<br/>2 glib x 2 arch = 4 个 tarball"]

    R --> IM["build-image.yml<br/>从 Release 下载 tarball"]
    IM --> ACR["ACR 多架构镜像<br/>PXB-glibGLIBC"]
```

打包内部流程：

```mermaid
flowchart LR
    S["PXB 源码"] --> C["低版本 glibc 编译"]
    C --> G["gather_libs<br/>收集第三方库到 lib/private"]
    G --> P["patchelf<br/>RPATH + SONAME + NEEDED"]
    P --> T["tar.gz<br/>解压即用"]
```

## 关键结论（速查）

- **可移植三要素**：低版本 glibc 编译 + `lib/private` 自带第三方库 + RPATH 指向 `$ORIGIN`。
- **patchelf 必须 ≥ 0.18**；必须 `--force-rpath --set-rpath`（顺序不能反）。
- **NEEDED / SONAME / 软链必须同时改**，只改一个会段错误。
- **多架构用原生 runner**：amd64 `ubuntu-latest`，arm64 `ubuntu-24.04-arm`，不要用 QEMU。
- **Release 以 PXB 版本为准**：tag `v<PXB>`，一个 Release 累积 4 个 tarball。
- **版本差异**：2.4 + aarch64 补 `prctl.h`；8.4 需要 OpenSSL ≥ 1.1.1（glib2.17 自编译 1.1.1w）。

## 相关链接

- 仓库：<https://github.com/lpx0312/xtrabackup-binary>
- PXB 源码：<https://github.com/percona/percona-xtrabackup>
- 官方下载中心：<https://www.percona.com/downloads/>
- 官方软件包仓库：<https://repo.percona.com/>
- 官方文档：<https://docs.percona.com/percona-xtrabackup/>
- 打包脚本蓝本：<https://github.com/percona/percona-xtradb-cluster/blob/8.0/build-ps/build-binary.sh>
