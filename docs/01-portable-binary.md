# 可移植二进制打包原理：patchelf、RPATH 与自包含依赖

> 本文解释 `pxb-build-binary.sh` 里 `gather_libs` / `set_runpath` / `replace_libs` 这一套逻辑
> **为什么必须这么做**。具体脚本原文见 [脚本与清单附录](09-scripts-appendix.md) B、C 节。
>
> 相关：[总览](00-overview.md)、[版本差异与编译补丁](02-version-matrix.md)

---

## 1. 一句话结论

**便携式二进制 = 在目标最低 glibc 环境编译 + 把第三方库收进 `lib/private` + 用 RPATH 指向 `$ORIGIN`。**

这三件事缺一不可：

1. 编译环境的 glibc 决定**兼容下限**（只能向前兼容）；
2. 第三方库必须随包携带，否则目标机缺库或 soname 不匹配；
3. 运行时查找路径必须写进 ELF 的 **RPATH**，不能依赖 `LD_LIBRARY_PATH`。

---

## 2. 兼容性边界：glibc 只能向前兼容

| 编译环境 | 产物可运行范围 | 说明 |
|----------|----------------|------|
| glibc 2.17（CentOS 7） | glibc ≥ 2.17 | 兼容性最广，推荐默认 |
| glibc 2.28（Rocky 8） | glibc ≥ 2.28 | 较新，能用新特性 |

原因：ELF 的符号版本（symbol versioning）在低版本 glibc 上编出来的二进制，只引用低版本符号；
在高版本 glibc 上运行时，高版本仍保留这些旧符号。反过来则不行。

> 不确定目标机 glibc 版本时，选 **2.17** 的包。

---

## 3. 编译环境：两套基础镜像

| 基础镜像 | 发行版 | glibc | gcc | 用途 |
|----------|--------|-------|-----|------|
| `xtrabackup:base-glib-2.17` | CentOS 7.9.2009 | 2.17 | devtoolset-11（amd64）/ devtoolset-10（arm64） | 老系统兼容 |
| `xtrabackup:base-glib-2.28` | Rocky 8.9 | 2.28 | gcc-toolset-12 | 主流系统 |

基础镜像只装编译依赖 + patchelf，不含 PXB 源码，可长期复用。CentOS 7 的 EOL 源配置、
devtoolset 架构差异见 [版本差异与编译补丁](02-version-matrix.md) 与项目 `AGENTS.md`。

---

## 4. patchelf：版本和参数都不能将就

### 4.1 必须 ≥ 0.18

基础镜像统一安装 **patchelf 0.19.1**（GitHub release 二进制）。

原因：`xtrabackup` 这种大型 ELF 有 256 个 notes，patchelf 0.10（yum 源里的版本）处理
`--force-rpath` / `--set-soname` 时会**静默失败**——退出码 0，但实际没改。这是最难排查的坑。

```bash
patchelf --version   # 应 >= 0.18
```

### 4.2 参数顺序不能反

```bash
patchelf --force-rpath --set-rpath '$ORIGIN/../lib/private' bin/xtrabackup
```

- **必须**先 `--force-rpath`，再 `--set-rpath`。
- 顺序反了会生成 `DT_RUNPATH`，而不是 `DT_RPATH`。
- `$ORIGIN` 必须用**单引号**，否则会被 shell 提前展开成空值。

---

## 5. RPATH vs RUNPATH

| 属性 | DT_RPATH（0xf） | DT_RUNPATH（0x1d） |
|------|------------------|---------------------|
| 是否传递给依赖库的依赖 | ✅ 会 | ❌ 不会 |
| 查找优先级 | 在 `LD_LIBRARY_PATH` 之前 | 在 `LD_LIBRARY_PATH` 之后 |
| 官方包用什么 | ✅ RPATH | ❌ |

为什么必须用 RPATH：`lib/private/libssl.so` 自己依赖 `libcrypto.so`。如果只给 `bin/xtrabackup`
设 RUNPATH，加载 `libssl` 时不会继承该路径，`libcrypto` 就可能找不到。RPATH 会传递给依赖库，
所以 `lib/private` 里的库互相依赖也能解析。

验证：

```bash
readelf -d bin/xtrabackup | grep -E '\(RPATH\)|\(RUNPATH\)'
# 期望看到 (RPATH)，不是 (RUNPATH)
```

---

## 6. 自包含三件套：NEEDED + SONAME + 软链

只改其中一个会段错误。三者必须同时改：

| 对象 | 改什么 | 示例 |
|------|--------|------|
| 二进制的 NEEDED | 带版本号 → 无版本号 | `libssl.so.1.1` → `libssl.so` |
| 库文件的 SONAME | 带版本号 → 无版本号 | `libssl.so.1.1` 的 SONAME → `libssl.so` |
| `lib/private` 软链 | 建无版本号软链 | `libssl.so -> libssl.so.1.1` |

为什么必须同时改：

- 动态链接器按 **NEEDED 的名字**找文件。NEEDED 是 `libssl.so`，就只会找 `libssl.so`，不会找 `libssl.so.1.1`。
- 找到文件后，还会校验文件的 **SONAME** 是否与 NEEDED 匹配。SONAME 还是 `libssl.so.1.1` 就失败。
- 软链负责把无版本号名字映射到真实文件。

对应脚本：

```bash
patchelf --replace-needed libssl.so.1.1 libssl.so bin/xtrabackup
patchelf --set-soname libssl.so lib/private/libssl.so.1.1
ln -sf libssl.so.1.1 lib/private/libssl.so
```

实际实现是通用逻辑：遍历每个 ELF 的 NEEDED，凡是 `libX.so.数字` 且 `lib/private` 里存在
对应无版本号软链的，就替换。这样 `bin/`、`lib/`、`lib/plugin/`、`lib/private/` 都能覆盖。

> 注意：只改 `lib/private` 里有的库。像 `libc.so.6` 这种系统库不在白名单里，不会被误改。

---

## 7. `lib/private` 收集逻辑

### 7.1 收集哪些库

脚本里的白名单（`LIBLIST`）覆盖 PXB 运行时会用到的第三方库：

```text
libssl.so libcrypto.so libaio.so libprocps.so libgcrypt.so
libsasl2.so libatomic.so libnuma.so libgssapi.so libldap_r-2.4.so.2
liblber-2.4.so.2 libreadline.so libtinfo.so libbrotlidec.so
libbrotlicommon.so librtmp.so libfreebl3.so libsmime3.so libnss3.so
libnssutil3.so libplds4.so libplc4.so libnspr4.so libtirpc.so
libncurses.so.5 libboost_program_options libprotobuf.so
libprotobuf-lite.so libicudata.so libicuuc.so libicui18n.so libicuio.so
```

其中 **`libssl.so` / `libcrypto.so` 是重点**：不同发行版的 OpenSSL 版本差异最大
（CentOS 7 是 1.0.2 的 `libssl.so.10`，Kylin V10 / Rocky 8 是 1.1.1 的 `libssl.so.1.1`）。
不自带就会跨发行版缺库。

### 7.2 怎么收集

`gather_libs <dir>` 对目录下每个 ELF 执行 `ldd`，命中白名单的库：

1. `readlink -f` 找到真实文件；
2. 拷贝到 `lib/private/`；
3. `patchelf --set-soname` 改成无版本号；
4. 在 `lib/private/` 建无版本号软链；
5. 把路径记到 `LIBPATH`，供 `replace_libs` 使用。

扫描范围：

```bash
gather_libs bin
gather_libs lib
[ -d lib/plugin ] && gather_libs lib/plugin
```

### 7.3 RPATH 设置范围

```bash
set_runpath bin        '$ORIGIN/../lib/private'
set_runpath lib/private '$ORIGIN'
[ -d lib/plugin ] && set_runpath lib/plugin '$ORIGIN/../private'
```

- `bin/xtrabackup` → `$ORIGIN/../lib/private`
- `lib/private/` 内的库 → `$ORIGIN`（互相依赖时能找到同目录）
- `lib/plugin/` 内的插件 → `$ORIGIN/../private`（即 `lib/private`）

### 7.4 NEEDED 替换范围

```bash
replace_libs bin
replace_libs lib
[ -d lib/plugin ] && replace_libs lib/plugin
replace_libs lib/private   # 库可能相互依赖（如 libssl 依赖 libcrypto）
```

---

## 8. 验证方法

### 8.1 编译机内验证

```bash
STAGE=$(ls -d output/stage-*/usr/local/percona-xtrabackup-* | head -1)

# 1. RPATH（不是 RUNPATH）
readelf -d "$STAGE/bin/xtrabackup" | grep -iE '\(RPATH\)|\(RUNPATH\)'

# 2. NEEDED 无版本号（libaio.so 而不是 libaio.so.1）
readelf -d "$STAGE/bin/xtrabackup" | grep NEEDED | grep -iE 'aio|procps|ssl|crypto'

# 3. ssl 从 lib/private 加载，不是 /lib64
ldd "$STAGE/bin/xtrabackup" | grep -iE 'libssl|libcrypto'

# 4. 运行
"$STAGE/bin/xtrabackup" --version
```

### 8.2 跨机验证（真正考验）

编译机环境不纯净（有完整 ssl 等），必须拷到**没有同版本系统库**的机器验证：

```bash
scp percona-xtrabackup-*.glibc*.tar.gz root@target:/root/

ssh root@target "
  rm -rf /tmp/v && mkdir /tmp/v
  tar -xzf /root/percona-xtrabackup-*.glibc*.tar.gz -C /tmp/v
  DIR=\$(ls -d /tmp/v/percona-xtrabackup-*)
  ldd \$DIR/bin/xtrabackup | grep 'not found' && echo '✗ 缺失' || echo '✓ 无缺失'
  \$DIR/bin/xtrabackup --version
"
```

建议目标机：

- Kylin V10 SP3（glibc 2.28，ssl 1.1.1）——验证 ssl 自包含
- Rocky 8 / CentOS 8（glibc 2.28）——验证 glib2.28 产物
- 任意 glibc ≥ 编译机的发行版——验证向后兼容

---

## 9. 常见坑清单

| 坑 | 现象 | 处理 |
|----|------|------|
| patchelf 0.10 | 退出码 0 但 RPATH/SONAME 没变 | 用 GitHub release 的 0.19.1 |
| `--force-rpath` 顺序反了 | 生成 RUNPATH，依赖库的依赖找不到 | 先 `--force-rpath` 再 `--set-rpath` |
| 只改 NEEDED | 启动段错误或 `cannot open shared object file` | NEEDED + SONAME + 软链三者一起改 |
| 只改 SONAME | 动态链接器找不到文件 | 同时改 NEEDED |
| 没收集 libssl/libcrypto | 跨发行版缺库 | 白名单包含 `libssl.so libcrypto.so` |
| `set -euo pipefail` + grep | 脚本静默退出，难排查 | 所有 `grep`/`awk` 管道加 `|| true` |
| `$ORIGIN` 没加引号 | 被 shell 展开成空 | 用单引号 `'$ORIGIN/...'` |

---

## 10. 参考实现

本项目的打包逻辑大量参考 Percona 官方 XtraDB Cluster 的构建脚本：

- <https://github.com/percona/percona-xtradb-cluster/blob/8.0/build-ps/build-binary.sh>

其中 `link()` 函数里的 `gather_libs` / `set_runpath` / `replace_libs` / `check_libs` 是上述逻辑的蓝本。
对照阅读时，重点看它如何：

- 用 `ldd` 找库并拷进 `lib/private`
- 用 `patchelf --force-rpath` 设 RPATH
- 用 `--replace-needed` / `--set-soname` 去掉版本号
- 最后用 `ldd | grep "not found"` 做闭环校验

---

## 11. 相关文档

- [总览](00-overview.md)
- [版本差异与编译补丁](02-version-matrix.md)
- [脚本与清单附录](09-scripts-appendix.md) —— `gather_libs` / `set_runpath` / `replace_libs` 完整原文、验证命令
