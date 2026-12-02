# PXB 便携式二进制构建：脚本与清单附录

> **本文是相关脚本与命令的唯一出处。** 收录 `lpx0312/xtrabackup-binary` 项目中已实跑通过的
> 流水线命令、构建脚本关键片段、验证与排障命令。正文只写思路，要整段抄的内容引用本文对应小节。
>
> **引用方**：
> - [总览](00-overview.md) —— A 节（触发命令）、D 节（本地构建）
> - [可移植二进制打包原理](01-portable-binary.md) —— B.5 节（打包函数）、C 节（验证）
> - [版本差异与编译补丁](02-version-matrix.md) —— B.1–B.4 节（版本差异、prctl、OpenSSL）
>
> 说明：脚本原文来自仓库当前版本，机器上改动脚本后请同步更新本文。

---

## A. 三条流水线触发与监控

### A.1 参数清单

| 工作流 | 输入 | 必填 | 默认 | 说明 |
|--------|------|:---:|------|------|
| `build-base-image.yml` | `glib_version` | ✅ | `2.28` | `2.28` / `2.17` |
| | `architecture` | ✅ | `all` | `all` / `amd64` / `arm64` |
| | `zone` | ❌ | 空 | 空=官方源；`cn`=南大镜像 |
| `build-binary.yml` | `PXB_VERSION` | ✅ | `8.0.35-36` | 原样传给 Dockerfile |
| | `glib_version` | ✅ | `2.28` | `2.28` / `2.17` |
| | `base_img_url` | ❌ | 空 | 空=Docker Hub；可填 ACR 前缀（带尾斜杠） |
| `build-image.yml` | `PXB_VERSION` | ✅ | `8.0.35-36` | 对应 Release tag `v<PXB>` |
| | `glib_version` | ✅ | `2.28` | 决定下载哪个 tarball |
| | `architecture` | ✅ | `all` | `all` / `amd64` / `arm64` |

### A.2 触发命令

```bash
# 1. 基础镜像（zone 留空 = 官方源；zone=cn = 南大镜像）
gh workflow run build-base-image.yml \
  -f glib_version=2.28 \
  -f architecture=all \
  -f zone=cn

# 1b. 官方源路径（不传 zone）
gh workflow run build-base-image.yml \
  -f glib_version=2.17 \
  -f architecture=all

# 2. 二进制（base_img_url 可选；ACR 前缀要带尾斜杠）
gh workflow run build-binary.yml \
  -f PXB_VERSION=8.0.35-36 \
  -f glib_version=2.28
# 可选：
#   -f base_img_url=registry.cn-hangzhou.aliyuncs.com/lpx03/

# 3. 发布镜像
gh workflow run build-image.yml \
  -f PXB_VERSION=8.0.35-36 \
  -f glib_version=2.28 \
  -f architecture=all
```

### A.3 监控与查看

```bash
# 最近几次运行
gh run list --workflow=build-base-image.yml --limit 5
gh run list --workflow=build-binary.yml --limit 5
gh run list --workflow=build-image.yml --limit 5

# 实时 watch（阻塞到结束；--exit-status 让失败时返回非 0）
gh run watch <run-id> --exit-status

# 只看失败步骤日志
gh run view <run-id> --log-failed

# 看某次运行的 job 列表和状态
gh run view <run-id>

# 查看 Release assets
gh release view v8.0.35-36 --json assets --jq '.assets[].name'

# 直接用 API 查 asset 名（镜像工作流下载前就是这么定位文件的）
gh api repos/lpx0312/xtrabackup-binary/releases/tags/v8.0.35-36 \
  --jq '.assets[].name'
```

> `wget` 不支持 glob，所以镜像工作流先用 Release API 拿到精确 asset 名，
> 再按 `Linux-x86_64.glibc<ver>` / `Linux-aarch64.glibc<ver>` 过滤后下载。

---

## B. 构建脚本关键片段

### B.1 版本号与 boost 目录判定

来源：`build/pxb-build-binary.sh`

```bash
# 版本号：XB_VERSION 一定有（PXB 自己的版本）；MYSQL_VERSION 只有 8.0+ 有（2.4 没有）
source "$SRC_DIR/XB_VERSION"
PXB_FULL_VER="${XB_VERSION_MAJOR}.${XB_VERSION_MINOR}.${XB_VERSION_PATCH}${XB_VERSION_EXTRA:-}"

# boost 目录命名：8.0+ 用 MYSQL_VERSION（如 boost_8.0.35），2.4 用 XB_VERSION（如 boost_2.4.29）
if [ -f "$SRC_DIR/MYSQL_VERSION" ]; then
    source "$SRC_DIR/MYSQL_VERSION"
    MYSQL_VER="${MYSQL_VERSION_MAJOR}.${MYSQL_VERSION_MINOR}.${MYSQL_VERSION_PATCH}"
else
    MYSQL_VER="${XB_VERSION_MAJOR}.${XB_VERSION_MINOR}.${XB_VERSION_PATCH}"
fi

BOOST_DIR="$OUT_DIR/boost_${MYSQL_VER}"
```

构建 Dockerfile 里从源码自动识别 boost 版本：

```bash
BOOST_CMAKE="$PXB_SRC_DIR/cmake/boost.cmake"
BOOST_PKG=$(grep -m1 'SET(BOOST_PACKAGE_NAME' "$BOOST_CMAKE" | sed -E 's/.*"([^"]+)".*/\1/')
BOOST_VER=$(echo "$BOOST_PKG" | sed -E 's/^boost_(.*)$/\1/' | tr '_' '.')
BOOST_TARBALL="${BOOST_PKG}.tar.bz2"
BOOST_URL="https://archives.boost.io/release/${BOOST_VER}/source/${BOOST_TARBALL}"
```

> 8.0 的 `BOOST_PACKAGE_NAME` 是 `boost_1_77_0`，2.4 是 `boost_1_59_0`；
> 统一用 `.tar.bz2`（`archives.boost.io` 所有版本都提供）。

### B.2 PXB 2.4 + aarch64 的 prctl 补丁

```bash
# PXB 2.4（基于 MySQL 5.7）在 aarch64 下编译报：
#   sql/mysqld.cc: error: 'prctl' was not declared in this scope
# 仅在 2.4 + aarch64 时打补丁，其它组合不受影响。
if [ "${XB_VERSION_MAJOR}" -lt 8 ] 2>/dev/null && [ "$(uname -m)" = "aarch64" ]; then
    MYCC="$SRC_DIR/sql/mysqld.cc"
    if [ -f "$MYCC" ] && ! grep -q 'sys/prctl.h' "$MYCC"; then
        echo ">>> [patch] PXB 2.4 + aarch64: 给 sql/mysqld.cc 补 #include <sys/prctl.h>"
        # 不依赖具体锚点行：在第一个 #include 之后插入，awk 保证只插一次
        awk '!done && /^#include / {print; print "#include <sys/prctl.h>"; done=1; next} 1' \
            "$MYCC" > "$MYCC.tmp" && mv "$MYCC.tmp" "$MYCC"
        grep -q 'sys/prctl.h' "$MYCC" || { echo "错误: patch prctl.h 失败"; exit 1; }
    fi
fi
```

### B.3 cmake 参数与 OpenSSL 探测

```bash
CMAKE_OPTS=(-DBUILD_CONFIG=xtrabackup_release
            -DCMAKE_BUILD_TYPE=RelWithDebInfo
            -DCMAKE_INSTALL_PREFIX="$INSTALL_PREFIX"
            -DWITH_BOOST="$BOOST_DIR")

# 8.0+ 才支持 DOWNLOAD_BOOST / WITH_MAN_PAGES
if [ "${XB_VERSION_MAJOR}" -ge 8 ] 2>/dev/null; then
    CMAKE_OPTS+=(-DDOWNLOAD_BOOST=1 -DWITH_MAN_PAGES=OFF)
fi

# glib2.17 基础镜像自编译了 OpenSSL 1.1.1；存在则指向它，否则走系统默认
if [ -d /usr/local/openssl-1.1 ]; then
    echo ">>> [cmake] 使用自编译 OpenSSL 1.1.1: /usr/local/openssl-1.1"
    CMAKE_OPTS+=(-DWITH_SSL=/usr/local/openssl-1.1)
fi

cmake "$SRC_DIR" "${CMAKE_OPTS[@]}"
make $MAKE_JFLAG
make install
```

### B.4 glib2.17 基础镜像编译 OpenSSL 1.1.1

来源：`base/Dockerfile-glib2.17`

```dockerfile
ARG OPENSSL_VERSION=1.1.1w

RUN set -e && \
    cd /tmp && \
    # GitHub release tag 用下划线（OpenSSL_1_1_1w），文件名用中划线（openssl-1.1.1w.tar.gz）
    OS_TAG=$(echo "${OPENSSL_VERSION}" | tr '.' '_' | sed 's/^/OpenSSL_/') && \
    OS_URL="https://github.com/openssl/openssl/releases/download/${OS_TAG}/openssl-${OPENSSL_VERSION}.tar.gz" && \
    echo "==> 下载 OpenSSL ${OPENSSL_VERSION}: $OS_URL" && \
    curl -fsSL -o openssl.tar.gz "$OS_URL" && \
    tar -xzf openssl.tar.gz && \
    cd "openssl-${OPENSSL_VERSION}" && \
    ./config \
        --prefix=/usr/local/openssl-1.1 \
        --openssldir=/usr/local/openssl-1.1 \
        shared zlib \
        -fPIC && \
    make -j"$(nproc)" && \
    make install_sw install_ssldirs && \
    cd / && rm -rf /tmp/openssl* && \
    # OpenSSL 1.1.1 在 CentOS 7 上装到 lib/（非 lib64），探测实际路径写 ldconfig
    OS_LIB=$(dirname "$(find /usr/local/openssl-1.1 -name 'libssl.so.1.1' | head -1)") && \
    echo "${OS_LIB}" > /etc/ld.so.conf.d/openssl-1.1.conf && \
    ldconfig && \
    ln -sf "${OS_LIB}/pkgconfig/openssl.pc" /usr/local/lib/pkgconfig/ 2>/dev/null || true && \
    echo "==> OpenSSL ${OPENSSL_VERSION} 安装完成 (lib: ${OS_LIB}):" && \
    /usr/local/openssl-1.1/bin/openssl version

# CentOS 7 默认无 PKG_CONFIG_PATH，直接设值，不拼接未定义变量
ENV PATH="/usr/local/openssl-1.1/bin:${PATH}" \
    PKG_CONFIG_PATH="/usr/local/openssl-1.1/lib/pkgconfig"
```

### B.5 可移植性打包函数（原文）

来源：`build/pxb-build-binary.sh`（与 `build-offline/pxb-build-binary.sh` 逐字节一致）

```bash
LIBLIST="libssl.so libcrypto.so libaio.so libprocps.so libgcrypt.so \
         libsasl2.so libatomic.so libnuma.so libgssapi.so libldap_r-2.4.so.2 \
         liblber-2.4.so.2 libreadline.so libtinfo.so libbrotlidec.so \
         libbrotlicommon.so librtmp.so libfreebl3.so libsmime3.so libnss3.so \
         libnssutil3.so libplds4.so libplc4.so libnspr4.so libtirpc.so \
         libncurses.so.5 libboost_program_options libprotobuf.so \
         libprotobuf-lite.so libicudata.so libicuuc.so libicui18n.so libicuio.so"

mkdir -p lib/private
LIBPATH=""

gather_libs() {
    local dir="$1"
    [ -d "$dir" ] || return 0
    local elf
    while IFS= read -r elf; do
        [ -z "$elf" ] && continue
        local lib
        for lib in $LIBLIST; do
            local src
            while IFS= read -r src; do
                [ -z "$src" ] && continue
                local real base without_suffix
                real=$(readlink -f "$src")
                base=$(basename "$real")
                # 无版本号 soname：libprocps.so.7.1.0 -> libprocps.so
                without_suffix=$(echo "$base" | sed -E 's/^((lib[A-Za-z0-9_.-]+)\.so).*/\1/')
                [ -L "$real" ] && continue
                [ "$base" = "$without_suffix" ] && continue
                LIBPATH+=" $src"
                if [ ! -f "lib/private/$base" ]; then
                    echo "  + 收集 $base (soname -> $without_suffix)"
                    rm -f "lib/private/$base" "lib/private/$without_suffix"
                    cp -v "$real" lib/private/
                fi
                # SONAME 改成无版本号（否则 NEEDED=libaio.so 与 SONAME=libaio.so.1 不匹配会崩溃）
                patchelf --set-soname "$without_suffix" "lib/private/$base" 2>/dev/null || true
                if [ ! -e "lib/private/$without_suffix" ]; then
                    ln -sf "$base" "lib/private/$without_suffix"
                fi
            done < <(ldd "$elf" 2>/dev/null | grep "$lib" | awk '{print $3}' || true)
        done
    done < <(find "$dir" -maxdepth 1 -type f -exec file {} \; | grep 'ELF' | cut -d: -f1 || true)
}

set_runpath() {
    local dir="$1" rpath="$2"
    [ -d "$dir" ] || return 0
    local elf
    while IFS= read -r elf; do
        [ -z "$elf" ] && continue
        echo "  ~ RPATH  $elf -> $rpath"
        patchelf --force-rpath --set-rpath "$rpath" "$elf"
    done < <(find "$dir" -maxdepth 1 -type f -exec file {} \; | grep 'ELF' | cut -d: -f1 || true)
}

replace_libs() {
    local dir="$1"
    [ -d "$dir" ] || return 0
    local elf
    while IFS= read -r elf; do
        [ -z "$elf" ] && continue
        local needed
        while IFS= read -r needed; do
            [ -z "$needed" ] && continue
            local devname
            devname=$(echo "$needed" | sed -E 's/^((lib[A-Za-z0-9_.-]+)\.so)\..*$/\1/')
            [ "$devname" = "$needed" ] && continue
            if [ -e "lib/private/$devname" ]; then
                echo "  ~ NEEDED $elf: $needed -> $devname"
                patchelf --replace-needed "$needed" "$devname" "$elf"
            fi
        done < <(readelf -d "$elf" 2>/dev/null | grep "NEEDED" | sed -E 's/.*\[(.*)\].*/\1/' || true)
    done < <(find "$dir" -maxdepth 1 -type f -exec file {} \; | grep 'ELF' | cut -d: -f1 || true)
}

gather_libs bin
gather_libs lib
[ -d lib/plugin ] && gather_libs lib/plugin

set_runpath bin '$ORIGIN/../lib/private'
set_runpath lib/private '$ORIGIN'
[ -d lib/plugin ] && set_runpath lib/plugin '$ORIGIN/../private'

replace_libs bin
replace_libs lib
[ -d lib/plugin ] && replace_libs lib/plugin
replace_libs lib/private
```

---

## C. 可移植性验证命令

### C.1 编译机内验证

```bash
STAGE=$(ls -d output/stage-*/usr/local/percona-xtrabackup-* | head -1)

# 1. RPATH（应是 RPATH，不是 RUNPATH）
readelf -d "$STAGE/bin/xtrabackup" | grep -iE '\(RPATH\)|\(RUNPATH\)'

# 2. NEEDED 无版本号（libaio.so 而非 libaio.so.1）
readelf -d "$STAGE/bin/xtrabackup" | grep NEEDED | grep -iE 'aio|procps|ssl|crypto'

# 3. ssl 自带（应从 lib/private 加载，不是 /lib64）
ldd "$STAGE/bin/xtrabackup" | grep -iE 'libssl|libcrypto'

# 4. 运行测试（不应段错误）
"$STAGE/bin/xtrabackup" --version
echo "退出码: $?"
```

### C.2 跨机验证

```bash
# 从容器/构建机拷出 tarball
scp percona-xtrabackup-*.glibc*.tar.gz root@target:/root/

# 目标机验证
ssh root@target "
  rm -rf /tmp/v && mkdir /tmp/v
  tar -xzf /root/percona-xtrabackup-*.glibc*.tar.gz -C /tmp/v
  DIR=\$(ls -d /tmp/v/percona-xtrabackup-*)
  ldd \$DIR/bin/xtrabackup | grep 'not found' && echo '✗ 缺失' || echo '✓ 无缺失'
  \$DIR/bin/xtrabackup --version
"
```

### C.3 安装后验证（使用者视角）

```bash
tar -xzf percona-xtrabackup-8.0.35-36-Linux-x86_64.glibc2.28.tar.gz -C /usr/local/
mv /usr/local/percona-xtrabackup-* /usr/local/xtrabackup
echo 'export PATH=/usr/local/xtrabackup/bin:$PATH' >> /etc/profile
source /etc/profile
ldd /usr/local/xtrabackup/bin/xtrabackup | grep "not found"
xtrabackup --version
```

---

## D. 基础镜像与本地构建

### D.1 构建基础镜像

```bash
cd base

# glib2.28（Rocky 8）
docker build -f Dockerfile-glib2.28 -t xtrabackup:base-glib-2.28 .

# glib2.17（CentOS 7）
docker build -f Dockerfile-glib2.17 -t xtrabackup:base-glib-2.17 .

# 国内构建（南大镜像加速 yum/DNF）
docker build -f Dockerfile-glib2.28 --build-arg ZONE=cn -t xtrabackup:base-glib-2.28 .
docker build -f Dockerfile-glib2.17 --build-arg ZONE=cn -t xtrabackup:base-glib-2.17 .

# 内网走代理下载 patchelf
docker build -f Dockerfile-glib2.28 \
  --build-arg GH_PROXY=https://gh.1102345.xyz/ \
  -t xtrabackup:base-glib-2.28 .

# 多架构（需要 buildx + QEMU；CI 用原生 runner，不这样跑）
docker buildx build --platform linux/amd64,linux/arm64 \
  -f Dockerfile-glib2.28 -t xtrabackup:base-glib-2.28 .
```

### D.2 验证基础镜像

```bash
docker run --rm xtrabackup:base-glib-2.28 bash -c '
  echo "patchelf: $(patchelf --version)";
  echo "glibc:   $(ldd --version | head -1)";
  echo "gcc:     $(gcc -dumpversion)";
'
```

### D.3 离线构建二进制（build-offline）

```bash
# 先准备源码包（首次或网络不通时）
cd build-offline/sources
bash download.sh                 # 全部 4 个文件
# bash download.sh pxb80         # 只下 8.0.35-36
# bash download.sh pxb24         # 只下 2.4.29
# DOWNLOAD_PROXY=http://x:y bash download.sh
cd ../../

cd build-offline
docker build -f Dockerfile \
  --build-arg BASE_IMAGE=xtrabackup:base-glib-2.28 \
  --build-arg PXB_TARBALL=percona-xtrabackup-8.0.35-36.tar.gz \
  --build-arg BOOST_TARBALL=boost_1_77_0.tar.bz2 \
  -t xtrabackup:8.0.35-36-glib2.28 .
```

### D.4 网络构建二进制（build）

```bash
cd build
docker build -f Dockerfile \
  --build-arg BASE_IMG_URL=registry.cn-hangzhou.aliyuncs.com/lpx03/ \
  --build-arg BASE_SYSTEM_VERSION=xtrabackup:base-glib-2.28 \
  --build-arg PXB_VERSION=8.0.35-36 \
  -t xtrabackup:8.0.35-36-glib2.28 .
```

> `BASE_IMG_URL` 留空 = 从 Docker Hub 拉；填 ACR 前缀时**带尾斜杠**。
> `xtrabackup:base-glib-*` 是自建镜像，Docker Hub 没有同名镜像，通常要填 ACR 前缀。

### D.5 提取产物

```bash
docker create --name tmp xtrabackup:8.0.35-36-glib2.28
docker cp tmp:/root/pxb-final.tar.gz .
docker rm tmp
```

---

## E. 排障命令

### E.1 buildx 产物提取失败（openat enable）

**现象**：编译 100% 成功，最后导出产物时报：

```text
failed to create enable: openat enable: permission denied
```

**背景**：buildx 用 `docker-container` 驱动，buildkitd 在独立容器里；
`easimon/maximize-build-space` 重挂载 `/var/lib/docker` 后，local exporter 往 host 写同步标记文件失败。
把 dest 改到 workspace + `chmod 777` **不能解决**。

**解法**：原生 runner 架构匹配时，用 `--load` + `docker create` + `docker cp`：

```bash
docker buildx build \
  --load \
  --build-arg "BASE_IMG_URL=${BASE_IMG_URL}" \
  --build-arg "BASE_SYSTEM_VERSION=${BASE_SYSTEM_VERSION}" \
  --build-arg "PXB_VERSION=${PXB_VERSION}" \
  -t "${BUILD_IMAGE_TAG}" \
  -f build/Dockerfile \
  build/

CID="pxb-extract-$$"
docker create --name "$CID" "${BUILD_IMAGE_TAG}" /bin/true >/dev/null
mkdir -p output
docker cp "$CID:/root/output/." output/ 2>/dev/null || true
docker cp "$CID:/root/pxb-final.tar.gz" output/ 2>/dev/null || true
docker rm -f "$CID" >/dev/null

# 只保留 tarball
find output/ ! -name '*.tar.gz' -type f -delete 2>/dev/null || true
find output/ -type d -empty -delete 2>/dev/null || true
```

> 前提：runner 与目标镜像同架构。amd64 job 用 `ubuntu-latest`，arm64 job 用 `ubuntu-24.04-arm`。

### E.2 多架构合并

```bash
docker buildx imagetools create \
  -t registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28 \
  registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28-amd64 \
  registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:8.0.35-36-glib2.28-arm64
```

> 不要用 `docker manifest create`：单架构镜像是 manifest list，`docker manifest create` 不接受。

### E.3 ACR 镜像备份与检查

```bash
# 在 registry 层面复制 tag（多架构 manifest 一起复制，不需要本地拉取）
docker buildx imagetools create \
  --tag registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:base-glib-2.17-back0810 \
  registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:base-glib-2.17

# 检查多架构 manifest
docker buildx imagetools inspect \
  registry.cn-hangzhou.aliyuncs.com/lpx03/xtrabackup:base-glib-2.17
```

### E.4 CI 日志定位

```bash
# 失败步骤
gh run view <run-id> --log-failed

# 搜索关键词（在完整日志里）
gh run view <run-id> --log | grep -E "ERROR|error:|failed|Cannot find|not declared"

# 只看某个 job
gh run view <run-id> --job <job-id> --log
```

常见错误关键词：

| 错误 | 含义 |
|------|------|
| `Cannot find a valid baseurl for repo: base` | CentOS 7 yum 源没配好（vault/altarch 路径） |
| `'prctl' was not declared` | PXB 2.4 + aarch64 缺 `sys/prctl.h` |
| `'SSL_set1_host' was not declared` | PXB 8.4 + OpenSSL 1.0.2，需 1.1.1 |
| `failed to create enable: openat enable` | buildx local exporter 权限问题，改 `--load` |
| `is a manifest list` | 用 `docker manifest create` 合并 buildx 镜像，改用 `imagetools create` |

---

## F. 规则速查

### F.1 Release / 文件名

| 项 | 规则 | 示例 |
|----|------|------|
| Release tag | `v<PXB_VERSION>` | `v8.0.35-36` |
| tarball | `percona-xtrabackup-<PXB>-Linux-<arch>.glibc<ver>.tar.gz` | `...-Linux-x86_64.glibc2.28.tar.gz` |
| 架构名 | amd64 → `x86_64`；arm64 → `aarch64` | — |
| 一个 Release 的资产 | 2 glib × 2 架构 = 4 个 | — |

### F.2 镜像 tag

| 项 | 规则 | 示例 |
|----|------|------|
| 基础镜像 | `xtrabackup:base-glib-<glib>` | `base-glib-2.28` |
| 单架构 | `<PXB>-glib<glib>-<arch>` | `8.0.35-36-glib2.28-amd64` |
| 多架构 | `<PXB>-glib<glib>` | `8.0.35-36-glib2.28` |

### F.3 环境变量（CI 脚本）

| 变量 | 用于 | 说明 |
|------|------|------|
| `PXB_VERSION` | `ci-build-binary.sh` / `ci-build-image.sh` | 必填 |
| `GLIB_VERSION` | 同上 | `2.17` / `2.28` |
| `ARCH` | 同上 | `amd64` / `arm64` |
| `BASE_IMG_URL` | `ci-build-binary.sh` | 留空=Docker Hub；可填 ACR 前缀（带尾斜杠） |
| `ALIYUN_REGISTRY` | `ci-build-image.sh` | ACR 地址，必填 |
| `ALIYUN_NAME_SPACE` | `ci-build-image.sh` | ACR 命名空间，必填 |

### F.4 PXB 版本速查

| PXB | MySQL | `MYSQL_VERSION` | boost | boost 目录 | 特殊处理 |
|-----|-------|:---:|-------|------------|----------|
| 2.4.29 | 5.7.44 | 无 | 1.59.0 | `boost_2.4.29` | aarch64 prctl patch |
| 8.0.35-36 | 8.0.35 | 有 | 1.77.0 | `boost_8.0.35` | — |
| 8.4.0-6 | 8.4.0 | 有 | 由 `boost.cmake` 识别 | `boost_<MYSQL>` | OpenSSL ≥ 1.1.1（glib2.17 自编译 1.1.1w） |
