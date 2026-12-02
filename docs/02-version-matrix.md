# PXB 版本差异与编译补丁（2.4、8.0、8.4）

> 本文记录 Percona XtraBackup 不同版本在**依赖、boost、OpenSSL、源码补丁**上的差异。
> 具体脚本原文见 [脚本与清单附录](09-scripts-appendix.md) B 节。
>
> 相关：[总览](00-overview.md)、[可移植二进制打包原理](01-portable-binary.md)

---

## 1. 版本矩阵

| 项 | PXB 2.4.29 | PXB 8.0.35-36 | PXB 8.4.0-6 |
|----|------------|----------------|--------------|
| MySQL 基线 | 5.7.44 | 8.0.35 | 8.4.0 |
| `MYSQL_VERSION` 文件 | **无**（版本号全用 `XB_VERSION`） | 有 | 有 |
| boost 版本 | 1.59.0 | 1.77.0 | 由源码 `cmake/boost.cmake` 自动识别 |
| boost 包格式 | `.tar.bz2` | `.tar.bz2` | `.tar.bz2` |
| boost 目录名 | `boost_2.4.29`（XB 版本） | `boost_8.0.35`（MYSQL 版本） | 同 8.0 规则 |
| cmake `DOWNLOAD_BOOST` | **不支持** | 支持 | 支持 |
| OpenSSL 最低要求 | 1.0.2 即可 | 1.0.2 即可 | **1.1.1+**（libkmip 用 `SSL_set1_host`） |
| gcc（glib2.28） | gcc-toolset-12 | gcc-toolset-12 | gcc-toolset-12 |
| gcc（glib2.17 amd64） | devtoolset-11 | devtoolset-11 | devtoolset-11 |
| gcc（glib2.17 arm64） | devtoolset-10 | devtoolset-10 | devtoolset-10 |
| 特殊补丁 | **aarch64 补 `prctl.h`** | 无 | 无（靠 OpenSSL 1.1.1 解决） |

---

## 2. PXB 2.4：没有 `MYSQL_VERSION`，boost 目录用 XB 版本

### 2.1 版本号来源

PXB 2.4 源码里没有 `MYSQL_VERSION` 文件，只有 `XB_VERSION`。脚本里的处理：

```bash
source "$SRC_DIR/XB_VERSION"
PXB_FULL_VER="${XB_VERSION_MAJOR}.${XB_VERSION_MINOR}.${XB_VERSION_PATCH}${XB_VERSION_EXTRA:-}"

if [ -f "$SRC_DIR/MYSQL_VERSION" ]; then
    source "$SRC_DIR/MYSQL_VERSION"
    MYSQL_VER="${MYSQL_VERSION_MAJOR}.${MYSQL_VERSION_MINOR}.${MYSQL_VERSION_PATCH}"
else
    MYSQL_VER="${XB_VERSION_MAJOR}.${XB_VERSION_MINOR}.${XB_VERSION_PATCH}"
fi
```

所以 2.4 的 boost 目录是 `boost_2.4.29`，不是 `boost_5.7.44`。

### 2.2 boost 必须本地提供

PXB 2.4 的 cmake **不支持** `DOWNLOAD_BOOST`。构建 Dockerfile 的流程是：

1. 从源码 `cmake/boost.cmake` 的 `BOOST_PACKAGE_NAME` 读出 boost 版本（2.4 为 `boost_1_59_0`）；
2. 从 `archives.boost.io` 下载 `.tar.bz2`；
3. 解压到 `/root/output/boost_2.4.29/`；
4. `pxb-build-binary.sh` 用 `-DWITH_BOOST="$BOOST_DIR"` 指向它。

> 注意：Dockerfile 的注释写的是“boost 自动从 `cmake/boost.cmake` 读取”，这是**构建层**的自动下载；
> PXB 2.4 自己的 cmake 仍然不会自动下载。两者不矛盾。

### 2.3 aarch64 的 prctl 补丁

**现象**：

```text
sql/mysqld.cc:1565:12: error: 'prctl' was not declared in this scope
```

**原因**：PXB 2.4（基于 MySQL 5.7）在 aarch64 上，`prctl` 定义在 `<sys/prctl.h>`，
但该头文件没有被自动包含。这个组合下需要显式 include。

**触发条件**（脚本里不区分 glibc）：

```bash
if [ "${XB_VERSION_MAJOR}" -lt 8 ] 2>/dev/null && [ "$(uname -m)" = "aarch64" ]; then
```

即：**PXB 2.4 + aarch64**。glibc 2.17 和 2.28 都会触发；实测两者都能正常编译。

**补丁方式**：在 `sql/mysqld.cc` 的第一个 `#include` 之后插入，幂等（已有则跳过）：

```bash
if [ -f "$MYCC" ] && ! grep -q 'sys/prctl.h' "$MYCC"; then
    awk '!done && /^#include / {print; print "#include <sys/prctl.h>"; done=1; next} 1' \
        "$MYCC" > "$MYCC.tmp" && mv "$MYCC.tmp" "$MYCC"
fi
```

不依赖具体锚点行（比如 `#include <sys/resource.h>` 不一定存在）；C 预处理不关心 include 顺序，
只要在 `prctl` 调用之前出现即可。

**影响范围**：只有 2.4 + aarch64 会打补丁；8.0 / 8.4、amd64 完全不受影响。

---

## 3. PXB 8.0：标准路径

- 有 `MYSQL_VERSION`，boost 目录 `boost_8.0.35`。
- boost 1.77.0，构建时从 `archives.boost.io` 下载 `.tar.bz2`。
- cmake 支持 `DOWNLOAD_BOOST`，但本项目仍用本地 boost（`-DWITH_BOOST`），
  并加 `-DDOWNLOAD_BOOST=1` 兜底（脚本对 `XB_VERSION_MAJOR >= 8` 自动加）。
- 无 prctl 问题，无 OpenSSL 1.1.1 强制要求。
- glib2.17 的系统 OpenSSL 1.0.2 足够。

---

## 4. PXB 8.4：OpenSSL 必须 ≥ 1.1.1

### 4.1 现象与根因

glib2.17（CentOS 7）上编译 PXB 8.4，amd64 和 arm64 都报：

```text
extra/libkmip/kmipclient/src/NetClientOpenSSL.cpp:151:9:
  error: 'SSL_set1_host' was not declared in this scope
```

`SSL_set1_host` 是 OpenSSL **1.1.0** 引入的 API，CentOS 7 自带的是 **OpenSSL 1.0.2k**，
没有这个函数。glib2.28（Rocky 8）自带 1.1.1，所以能过。

PXB 8.4 新增了 libkmip 的 `NetClientOpenSSL.cpp`，用于 KMIP 客户端的 TLS 主机名校验，
因此对 OpenSSL 的最低要求从 1.0.2 提高到 **1.1.1**。

### 4.2 解决方案：在 glib2.17 基础镜像里自编译 OpenSSL 1.1.1

**改动位置**：`base/Dockerfile-glib2.17`

- 新增 `ARG OPENSSL_VERSION=1.1.1w`（1.1.1 分支最终版）。
- 用 devtoolset 的 gcc 编译到 `/usr/local/openssl-1.1`，不覆盖系统 OpenSSL 1.0.2
  （CentOS 7 自身工具仍用 1.0.2，互不干扰）。
- `./config --prefix=/usr/local/openssl-1.1 --openssldir=/usr/local/openssl-1.1 shared zlib -fPIC`。
- `make -j"$(nproc)" && make install_sw install_ssldirs`。
- 通过 `ldconfig` + `PATH` + `PKG_CONFIG_PATH` 暴露给后续编译。

**cmake 侧**：`pxb-build-binary.sh` 检测目录存在时加 `-DWITH_SSL`：

```bash
if [ -d /usr/local/openssl-1.1 ]; then
    echo ">>> [cmake] 使用自编译 OpenSSL 1.1.1: /usr/local/openssl-1.1"
    CMAKE_OPTS+=(-DWITH_SSL=/usr/local/openssl-1.1)
fi
```

- glib2.17：目录存在 → 用 1.1.1 编译。
- glib2.28：目录不存在 → 走默认 `system`（系统 1.1.1），行为不变。

### 4.3 三个实现细节（都踩过）

| 细节 | 错误做法 | 正确做法 |
|------|----------|----------|
| GitHub release tag | `OpenSSL-1.1.1w`（连字符） | `OpenSSL_1_1_1w`（下划线），脚本用 `tr '.' '_'` 动态生成 |
| 库安装路径 | 写死 `/usr/local/openssl-1.1/lib64` | OpenSSL 1.1.1 在 CentOS 7 上装到 `lib/`；用 `find -name 'libssl.so.1.1'` 动态探测 |
| `PKG_CONFIG_PATH` | `ENV PKG_CONFIG_PATH=${PKG_CONFIG_PATH}:/usr/local/...` | 未定义变量会触发 buildx lint warning；直接写新路径，不拼接旧值 |

### 4.4 打包侧自动兼容

`gather_libs` 的白名单是 `libssl.so` / `libcrypto.so`（前缀匹配）。
OpenSSL 1.1.1 的真实文件名是 `libssl.so.1.1`，能被匹配到：

- 收集到 `lib/private/libssl.so.1.1`
- SONAME 改成 `libssl.so`
- 建软链 `libssl.so -> libssl.so.1.1`

所以最终 tarball 自带 1.1.1，运行时不需要目标机有同版本 OpenSSL。

### 4.5 变更前先备份基础镜像

基础镜像是长期复用的，改 OpenSSL 前建议先在 ACR 层面备份 tag：

```bash
docker buildx imagetools create \
  --tag registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:base-glib-2.17-back0810 \
  registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:base-glib-2.17
```

`imagetools create` 直接在 registry 复制多架构 manifest，不需要本地拉取。出问题可快速回滚 tag。

---

## 5. 实测矩阵

| PXB 版本 | glibc 2.17 amd64 | glibc 2.17 arm64 | glibc 2.28 amd64 | glibc 2.28 arm64 |
|----------|:---:|:---:|:---:|:---:|
| 2.4.29 | ✅ | ✅（prctl patch 后） | ✅ | ✅ |
| 8.0.35-36 | ✅ | ✅ | ✅ | ✅ |
| 8.4.0-6 | ✅（OpenSSL 1.1.1） | ✅（OpenSSL 1.1.1） | ✅ | ✅ |

每个 ✅ 对应一个 Release asset（tarball），文件名带架构和 glibc 后缀。

---

## 6. 新增/升级 PXB 版本时的检查清单

1. **看版本文件**
   - `XB_VERSION`：一定有。
   - `MYSQL_VERSION`：8.0+ 有，2.4 没有；决定 boost 目录名。
2. **看 boost**
   - `cmake/boost.cmake` 里的 `BOOST_PACKAGE_NAME` 是什么版本。
   - 目录名：8.0+ 用 `boost_<MYSQL_VERSION>`，2.4 用 `boost_<XB_VERSION>`。
   - 2.4 不支持 `DOWNLOAD_BOOST`，必须本地提供。
3. **看 OpenSSL**
   - 8.4+ 检查 `extra/libkmip` 是否使用 1.1.1+ API（如 `SSL_set1_host`）。
   - glib2.17 需要 `/usr/local/openssl-1.1`；glib2.28 系统 1.1.1 足够。
4. **看架构补丁**
   - 2.4 + aarch64 是否需要 `#include <sys/prctl.h>`。
5. **看 gcc toolset**
   - glib2.28 → gcc-toolset-12。
   - glib2.17 amd64 → devtoolset-11；arm64 → devtoolset-10（aarch64 SCL 没有 devtoolset-11 的 gcc 本体）。
6. **跑验证**
   - 先本地 `docker build --platform linux/amd64` / `linux/arm64` 各跑一次基础镜像。
   - 再触发 `build-binary.yml`，确认两个架构都出 tarball。
   - 最后在目标机 `ldd | grep "not found"` + `--version`。

---

## 7. 相关文档

- [总览](00-overview.md)
- [可移植二进制打包原理](01-portable-binary.md)
- [脚本与清单附录](09-scripts-appendix.md) —— prctl patch、OpenSSL 检测、boost 目录判定完整原文
