[![README](https://img.shields.io/badge/README-CNJN%2FZTE--MESH-2f81f7?style=for-the-badge&logo=github&logoColor=white)](https://github.com/cnjn/zte-mesh#readme)

# zte-mesh

把原厂 `multiapd` 装进私有沙箱、当普通 OpenWrt 包来用，让刷了 ImmortalWrt 的机器能给中兴原厂子路由下发 Wi-Fi 配置。

**这个仓库是 [cnjn/zte-mesh](https://github.com/cnjn/zte-mesh) 的 fork。**
协议实现、沙箱原理、原厂数据库逆向、各功能项的实测记录都在上游，那些文档仍然是唯一权威，请先读上游的 README 和 `docs/`。

本 README 只写 fork 之后加的东西：**多平台打包、各平台的编译期要求、各平台的安装方法**。

---

## 一、已适配的平台

四个包里只有 launcher 是机器码，必须按架构分开；另外三个是 `arch: all`，三个平台通用。

| 平台 | OpenWrt target | 装哪个 launcher | 状态 |
| --- | --- | --- | --- |
| ZTE ZX279133（SR1010 / SR1010 MAX） | `zte/zx279133` | `zte-mesh-launcher-a53` | 包可编出；真机未验 |
| MediaTek MT7986 / MT7981（Filogic 8x0） | `mediatek/filogic` | `zte-mesh-launcher-a53` | **N60 Pro（MT7986）已实测** |
| Qualcomm IPQ6010 / IPQ8072 | `qualcommax/ipq60xx`、`ipq807x` | `zte-mesh-launcher-a53` | 包可编出；真机未验 |
| Rockchip RK3399 / RK3588（大小核通用） | `rockchip/armv8` | `zte-mesh-launcher-aarch64` | 包可编出；真机未验 |
| x86_64（盒子 / VM / 实验室） | `x86/64` | `zte-mesh-launcher-x86` | **已实测**（QEMU + 模拟器） |

三条 launcher 包安装的文件路径完全一样（`/usr/libexec/zte-mesh/{ns-run,mesh-search}`），
**互斥，只能装其中一个**，装错架构会在 `apk add` 阶段被 `Architecture` 字段拒绝。

---

## 二、编译期要求

### 2.1 内核选项（能原生跑 ARM32 的平台才需要）

原厂 `multiapd` 是 **ELF32 ARM**（`e_machine 0x28`，解释器 `/lib/ld-linux.so.3`）。
arm64 内核要原生执行它，必须满足：

下面这一组**已在磊科 N60 Pro（MT7986，`aarch64_cortex-a53`，落 `mediatek/filogic`）实机验证**：

| 选项 | 作用 | 缺了会怎样 |
| --- | --- | --- |
| `CONFIG_COMPAT=y` | 允许 AArch32 用户态 | `execv errno=8`（`ENOEXEC`），controller 每 5 秒重启一次 |
| `CONFIG_COMPAT_32BIT_TIME=y` | 32 位 futex 的 time32 变体 | glibc 直接 `abort()`，日志里 `exit_code: 134` |
| `CONFIG_SYSVIPC=y` | 原厂数据库是 SysV 共享内存（`shmat`） | 沙箱起不来，`multiapd` attach 失败 |
| `CONFIG_PACKET=y` | 沙箱内的抓包 / 注入 | N60 Pro 上随这组配置一起验证；未单独做反向验证 |
| `CONFIG_VETH=m`（或 `=y`） | 沙箱私有线路是一对 veth | `ns-run` 以 `errno=2` 退出 |
| `CONFIG_NET_SCH_FQ=m` | 队列规则 | N60 Pro 上随这组配置一起验证；未单独做反向验证 |

前三条不是"保险起见加上的"，是能直接把现象对上号的：`errno=8` / `exit_code: 134` / `errno=2`
都在这台机器上复现过，加回对应选项后消失。

粘到目标 target 的 `config-6.x` / `config-7.x` 里即可：

```
CONFIG_COMPAT=y
CONFIG_COMPAT_32BIT_TIME=y
CONFIG_SYSVIPC=y
CONFIG_PACKET=y
CONFIG_VETH=m
CONFIG_NET_SCH_FQ=m
```

| 平台 | 现状 |
| --- | --- |
| `mediatek/filogic`（N60 Pro = MT7986 / Filogic 8x0） | generic 里是 `# CONFIG_COMPAT is not set`，**要自己加**；上面这组就是在这台上验的 |
| `zte/zx279133` | 上游 `config-7.3` **已经全带**，不用改 |
| `qualcommax/*`、`rockchip/armv8` | 同 `mediatek/filogic`，generic 默认没开，要自己加 |

### 2.2 用户态依赖

包自身只声明 `+zte-mesh +ip-full` 两个依赖（`zte-mesh-launcher-*` 的 `DEPENDS`）。

下面三个是**运行时前置条件**，不写进 `DEPENDS`：

```
ip-full             # 已经在 DEPENDS 里
kmod-veth           # 沙箱私有线路是一对 veth，缺了 launcher 以 errno=2 退出
kmod-sched-core     # 流量整形规则用
```

不写成依赖的原因有两条：

- 装的时候：`kmod-*` 带内核 vermagic，写进依赖等于把包锁死在某一次内核编译上，换个固件就装不进去；
  而且目标设备普遍没有 apk 源，写进去也解析不到。
- 编的时候：`+kmod-veth` 会把整个 kernel 包拖进构建图，连带 `linux-firmware` 和一串宿主库，
  三个包的小活变成整份镜像编译。

装之前自己确认这三个在：

```sh
apk info -e ip-full kmod-veth kmod-sched-core
lsmod | grep -w veth
```

### 2.3 中文：内置，不编译翻译包

不要选任何 `CONFIG_LUCI_LANG_*`。选中语言只会额外生成一个
`luci-i18n-zte-mesh-zh-cn` 附加包，而这里不需要它：

- 翻译早就编好成 `zte-mesh.zh-cn.lmo`，放在
  `openwrt/luci-app-zte-mesh/root/usr/lib/lua/luci/i18n/` 里，随主包一起装；
- `root/etc/uci-defaults/90_luci-app-zte-mesh-lang` 首次启动把
  `luci.main.lang` 设成 `zh_cn`（已经被人改过就不覆盖）。

所以产物只有**三个**包，界面语言默认就是中文。

### 2.4 x86_64 的特殊要求：自带 ARM 模拟器

x86_64 内核**永远不能**执行 ARM32，这不是配置问题。`ns-run`、`mesh-search` 本身是 x86_64，
能跑；它们 exec 的原厂 `multiapd` 需要一个模拟器，放在私有根内部：

```sh
# 取一份与设备同架构（x86_64）的 qemu
apt-get download qemu-user-static && dpkg-deb -x qemu-user-static_*.deb /tmp/q
scp /tmp/q/usr/bin/qemu-arm-static root@<设备>:/usr/lib/zte-mesh/root/qemu-arm-static
ssh root@<设备> chmod 755 /usr/lib/zte-mesh/root/qemu-arm-static
```

**这个文件不在任何包里**，是上游的明确取舍（体积、必须与宿主架构匹配、`arch: all` 覆盖不了两种设备）。
不放的话服务会以 `execv errno=8 (ENOEXEC)` 退出，日志里会写清楚该放哪里。

---

## 三、安装

### 3.1 通用前提

原厂固件和多数 snapshot 镜像**没有配软件源**（`/etc/apk/repositories` 不存在），
所以按名字 `apk add zte-mesh` 是下不动的，只能本地文件安装：

```sh
scp zte-mesh-*.apk zte-mesh-launcher-*.apk luci-app-zte-mesh-*.apk root@<设备>:/tmp/
```

安装顺序（`zte-mesh` 提供运行环境和 init，launcher 提供二进制，luci 只提供界面）：

```sh
ssh root@<设备> '
  apk add --allow-untrusted /tmp/zte-mesh-*.apk
  apk add --allow-untrusted /tmp/zte-mesh-launcher-*.apk
  apk add --allow-untrusted /tmp/luci-app-zte-mesh-*.apk
'
```

> 通配符会同时匹配到多个文件时请写全名。`--allow-untrusted` 是因为本地包没有签名。

### 3.2 ARM 平台（ZX279133 / Filogic / IPQ / RK3399 / RK3588）

装对应架构的 launcher，然后：

```sh
/etc/init.d/zte-mesh enable
/etc/init.d/zte-mesh start
sleep 8
cat /run/zte-mesh/state.json          # running 应为 true，daemon_restarts 应为 0
logread | grep -E 'ns-run|ZTE_DB_SANDBOX' | tail -20
```

判定走的是原生还是模拟：

```sh
logread | grep 'ZTE_DB_SANDBOX emulator='   # 有这行=在用模拟器；没有=原生
```

内核没开 `CONFIG_COMPAT` 时会看到 `execv errno=8`，回去看 2.1。

### 3.3 x86_64 平台

先按 2.4 放好 `qemu-arm-static`，再按 3.2 的步骤。启动后 `ps` 里应该能看到两个
`qemu-arm-static` 进程（probe 和 daemon 各一个），这是正常的。

### 3.4 装完看界面

LuCI → **网络 → 中兴组网**（`admin/network/zte-mesh`）。
界面的表格和状态胶囊按主题规范画，vantage / argon / footstrap 都适配过。

---

## 四、构建

### 4.1 用 CI（推荐）

`.github/workflows/build-apk.yml` 固定用 `VIKINGYFY/immortalwrt@owrt` 的快照树编包（不提供版本填写项），下拉只剩架构 `all` / `x86` / `a53` / `aarch64`，
在 Actions 页面手动触发，或推送 `openwrt/**` 时自动跑。产物是每个架构一个 artifact，
内含四个 apk 加 `sha256sums.txt`。

### 4.2 本地

```sh
# 在 ImmortalWrt 源码树里把本仓库的 openwrt/ 当一个 feed
echo "src-link zte_mesh /path/to/zte-mesh/openwrt" >> feeds.conf.default
./scripts/feeds update -a && ./scripts/feeds install -a

# 三选一，按目标架构
CONFIG_PACKAGE_zte-mesh=m
CONFIG_PACKAGE_zte-mesh-launcher-a53=m      # 或 -aarch64 / -x86
CONFIG_PACKAGE_luci-app-zte-mesh=m
# 不要选 CONFIG_LUCI_LANG_*：中文 lmo 已经在 luci-app 包内

make defconfig
make package/feeds/zte_mesh/zte-mesh/compile \
     package/feeds/zte_mesh/zte-mesh-launcher-a53/compile \
     package/feeds/zte_mesh/luci-app-zte-mesh/compile
```

### 4.3 产物

| 文件 | arch |
| --- | --- |
| `zte-mesh-0.1.0-r10.apk` | all |
| `zte-mesh-launcher-a53-0.1.0-r1.apk` | aarch64_cortex-a53 |
| `zte-mesh-launcher-aarch64-0.1.0-r1.apk` | aarch64_generic |
| `zte-mesh-launcher-x86-0.1.0-r1.apk` | x86_64 |
| `luci-app-zte-mesh-0.1.0-r7.apk` | all（内含 `zte-mesh.zh-cn.lmo`） |

---

## 五、这个 fork 与上游的差异

| 改动 | 说明 |
| --- | --- |
| launcher 拆成三个包 | 上游只有一个 `zte-mesh-launcher`，`PKGARCH` 写死 `aarch64_cortex-a53`；拆成 `-a53` / `-aarch64` / `-x86`，并去掉 `@(TARGET_zte\|\|TARGET_qualcommax)` 这个构建期门控 |
| LuCI 状态表重画 | 表格直接挂 `.cbi-section`、标签格用 `.td`（不是 `.th`）、状态胶囊改用自有类 + 主题变量回退，去掉内联十六进制 |
| 中文内置 | `lmo` 装进 `luci-app` 主包，`uci-defaults` 把默认语言设为 `zh_cn`；不编译 `luci-i18n-*` |
| 多架构 CI | `.github/workflows/build-apk.yml`，arch 下拉 `all` / `x86` / `a53` / `aarch64` |

---

## 六、验证状态

**已实测**
- x86_64（ImmortalWrt SNAPSHOT，QEMU）：四件包装上后服务起得来，
  `state.json` 里 `running: true`、`daemon_restarts: 0`，沙箱与模拟器日志符合预期
- 界面在 vantage / argon / footstrap 三个主题下均无横向溢出、表格末行与卡片底对齐

**有风险**
- `kmod-veth` 等内核模块依赖把包锁死在同一内核版本上，跨固件不能复用
- ARM 平台只验证到"包能编出来"，没有真机跑过

**未验证**
- ZX279133 / Filogic / IPQ / Rockchip 上的端到端组网
- `apk add` 在真机上解 `kmod-veth` 依赖的完整链路（实验室那台是手工放的二进制，没走包管理）

---

上游文档：[README](https://github.com/cnjn/zte-mesh#readme) ·
[ARCHITECTURE](https://github.com/cnjn/zte-mesh/blob/main/docs/ARCHITECTURE.md) ·
[DEVELOPMENT](https://github.com/cnjn/zte-mesh/blob/main/docs/DEVELOPMENT.md) ·
[FEATURE_STATUS](https://github.com/cnjn/zte-mesh/blob/main/docs/FEATURE_STATUS.md)

---

<p align="center">
  <img src="docs/assets/fatfish.jpg" width="320" alt="吃白饭的蓝色大肥鱼">
</p>

<p align="center">本项目由大肥鱼全权修改，爆炸概不负责</p>
