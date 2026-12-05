# OpenSysprepDriver

`OpenSysprepTool` 的系统部署测试用驱动集合。

- 远端：https://github.com/misakano7545/OpenSysprepDriver
- 主项目：https://github.com/misakano7545/OpenSysprepTool

## 这是什么

从 **系统总裁 SC 3.0.0.178**（`FUNK.exe` 内嵌的口令加密 7z 包）中提取的存储控制器驱动，
用于系统封装（sysprep）场景下给目标镜像预置 SRS（SATA / RAID / SCSI）驱动。

**本仓库不是 SC 的一部分，也不含 SC 的任何代码。** 这里的驱动全部是第三方厂商或
微软随 Windows 分发的成品文件，SC 只是把它们收集起来打了个包。

## 来源与提取方式

| 项 | 值 |
|---|---|
| 来源产物 | `FUNK.exe`（SC 3.0.0.178 的驱动包载体，`ScSRS.exe` 5.2.0.1） |
| 容器 | 5 个 7z，其中 4 个口令加密（AES-256，头部也加密） |
| 原始规模 | 596 文件 / 53.2 MB |
| 本仓库 | **294 文件 / 33.3 MB**（`srs/` + `vmd/` + `srs64/`） |

提取过程见主仓库 `docs/` 下的驱动清单说明。所有文件带 SHA-256 校验值，见 `manifest.json`。

## 结构

```
srs/     厂商 SRS 驱动包，x86（注册表绑定式，见下）
  ALI(ULI) AMD ITE Intel JMicron MS Marvell SIS VIA nVIDIA
  <厂商>/<序号>/drivers/*.sys    驱动二进制（全部 i386）
  <厂商>/<序号>/Drv.reg          绑定的注册表项（当前系统用）
  <厂商>/<序号>/Drv.pesrs        同一内容，离线挂载 hive 用
srs64/   Win7 x64 SRS 切片（SC 的 FUND 包，见下）
  win7x64srs.reg                 980 条 CDD + 2 条 Class 过滤器
  System32/drivers/*.sys         65 个驱动（全部 amd64）
  System32/*.dll, wdcfg.exe      协同安装器 / RAID 配置工具
  System32/DriverStore/FileRepository/<pkg>/   27 个完整驱动包（inf+sys+cat+dll）
vmd/     Intel RST VMD（标准驱动包）
  intel/rstvmd/<版本>/iaStorVD.{inf,sys,cat}
```

## 两种驱动，两种用法 —— 这点很重要

### `srs/` —— 注册表绑定式，**不能用 `dism /add-driver`**

`srs/` 下**没有 `.inf`，也没有 `.cat`**。每个包里是裸 `.sys` + 两份注册表内容：

```
Drv.reg    [HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\CriticalDeviceDatabase\...]
Drv.pesrs  [HKEY_USERS\DCSRS\ControlSet001\Control\CriticalDeviceDatabase\...]
```

两份是**同一内容、只差 hive 前缀**：
- `Drv.reg` 写当前系统（`HKLM\SYSTEM`）
- `Drv.pesrs` 写离线挂载的目标系统（`HK_USERS\DCSRS`，`DCSRS` 是 SC 用的挂载点名字）

注入方式因此是**离线注册表注入**，不是驱动安装：

1. `RegLoadKey` 挂载目标镜像的 `SYSTEM` hive 到临时键
2. 把 `<name>.sys` 复制到 `<目标>\Windows\System32\drivers\`
3. 写 `ControlSet00x\Services\<name>`（Type / Start / ImagePath）
4. 写 `ControlSet00x\Control\CriticalDeviceDatabase\<硬件ID>`（`ClassGUID` + `Service`）
5. `RegUnLoadKey` 卸载

一共 **1555 条 CriticalDeviceDatabase 条目 + 201 条 Services 条目，覆盖 81 个存储控制器服务**
（`pciide` `IntelIDE` `aliide` `viaide` `iaStor` `iaStor47` `iaStor78` `ahci8086` `ahcix86`
`mvSata` `mv61xx` `mv64xx` `mv91xx` `nvgts` `nvraid` `nvatabus` `JRAID` `SiSRaid2` `SiSRaid4`
`viamraid` `symc8xx` `mraid35x` `adpu160m` `aic78xx` `dac960nt` `perc2` `vmscsi` 等）。

> 想用这批驱动，`OpenSysprepTool` 的 `--inject-drivers` 必须实现上面这套离线 hive 注入，
> 光做 `dism /add-driver` 是用不上的。

### `srs64/` —— Win7 x64 SRS，走 DriverStore + CDD 绑定

这是 SC 给 64 位目标准备的另一套：**不是** `srs/` 的 x64 编译版，而是从一个真实的
Win7 x64 安装里切出来的驱动仓库（`FUND` 包），结构就是 Windows 自己的：

```
win7x64srs.reg
  [HKLM\SYSTEM\ControlSet001\Control\CriticalDeviceDatabase\*NVRAID20]
  "Service"="nvrd64"
  "DriverPackageId"="nvrd64.inf_amd64_neutral_47389fb7dbed30ad"
  [HKLM\SYSTEM\ControlSet001\Control\Class\{4D36E965-...}]
  "LowerFilters"=hex(7):69,00,61,00,53,00,74,00,6f,00,72,00,46,00,...
```

关键在 `DriverPackageId`：CDD 条目直接指向 `DriverStore\FileRepository` 里的包，
PnP 靠它自己把 `Services` 键建出来 —— 所以这个 `.reg` 里**一条 `Services` 都没有**，
和 `srs/Drv.reg` 那种「自己写服务键」的形态完全不同。

注入顺序（`OpenSysprepTool` 的 `core/drvpack` 就是这么做的）：

1. `System32/DriverStore/FileRepository/<pkg>/*.inf` 交给
   `pnputil /add-driver <inf> /install`，由 Windows 自己把包装进 DriverStore
2. 把 `System32/drivers/*.sys` 拷到 `<系统盘>\Windows\System32\drivers\`
3. 把 `System32/*.dll`、`wdcfg.exe` 拷到 `<系统盘>\Windows\System32\`
4. 导入 `win7x64srs.reg` 里的 CDD 条目到目标 `HKLM\SYSTEM`

第 1 步**不能**改成直接拷目录：`System32\DriverStore\FileRepository` 的 ACL 只给
`NT AUTHORITY\SYSTEM`，提到管理员也还是「拒绝访问」（实测）。而且包必须经 pnputil
登记，`DriverPackageId` 才对得上。

第 4 步只写 `CriticalDeviceDatabase`。`win7x64srs.reg` 里另有 2 条
`Control\Class` 的 `LowerFilters`（把 `iaStorF` / `IaNVMe` 挂到 CDROM 与 DiskDrive 类上），
**默认不写** —— 那些过滤驱动要等 PnP 装包才存在，先挂上去会让整类设备起不来。

覆盖的控制器（25 个服务名）：`JRAID` `asstor64` `ADP80XX` `arcsas` `LSI_SAS2` `nvstor64`
`iaStor` `iaStorA` `mv61xx` `LSI_SAS3` `mvs94xx` `archba` `mvSata` `IaNVMe` `nvrd64`
`mv91cons` `rcraid` `nvumi` `amd_sata` `ahcix64s` `secnvme` `VSTXRAID` `mv64xx` `rccfg` `3ware10k`

**全部 67 个 `.sys` 的 PE Machine 都是 `0x8664`（amd64）。** 这一点是硬要求：
`srs/` 那批是 `0x014c`（i386），混进 64 位系统会让目标机停在 `0xc0000359`。

### `vmd/` —— 标准驱动包，可以用 `dism /add-driver`

`vmd/` 下是正规的 Intel RST VMD 驱动包（`.inf` + `.sys` + `.cat`），面向新平台 NVMe 硬盘
识别（12 代酷睿起的 VMD 控制器）。用法就是标准的：

```
dism /image:<挂载点> /add-driver:<inf 路径> /recurse
```

## 本仓库含什么、不含什么

**含**：`srs/` 下第三方厂商的 SRS 包 + `vmd/` 下的 Intel VMD 包。

**不含**（已剔除，共 503 文件 / 40.6 MB）：

| 剔除内容 | 文件数 | 大小 | 理由 |
|---|---|---|---|
| `FUNE/` —— x86 的 `System32\{drivers, DriverStore, catroot}` 副本 | 232 | 19.5 MB | x86 目标用 `srs/` 就够了，`srs64/` 已覆盖 64 位 |
| `FUND/catroot/` —— 33 个 `oem6xx.cat` | 33 | 0.5 MB | 安装时按目标机自己的编号生成，拷过去会撞号 |
| `FUNB/MS/` 里 37 个版本信息标为 Microsoft 的 `.sys` | 37 | 1.0 MB | 微软 in-box，目标机本来就有 |

`FUND` 的 `System32\drivers` 与 `DriverStore` 之间有 80 组同名同内容文件，这里**两份都保留**，
保持 SC 的原始布局，注入端不必自己推「哪个文件该放哪」。

## 版权声明

**本仓库不主张对这些文件的任何权利。**

- 所有驱动的著作权归各自权利人所有（Intel、AMD、NVIDIA、Marvell、VIA、SiS、JMicron、
  ITE、ALi/ULi、Microsoft、LSI Logic、Adaptec、QLogic、Symbios、Mylex、Promise、
  American Megatrends、VMware 等）
- 文件未经修改，按原样收录，`manifest.json` 里带 SHA-256 供校验
- 收录目的是让 `OpenSysprepTool` 的部署流程可复现测试，**不是再分发**
- **权利人若要求删除，立即移除对应文件**
- 本仓库的 `LICENSE` 只覆盖本 README 与 `manifest.json` 这类原创文本，**不覆盖任何驱动文件**

如果你是要给自己的机器做封装，**建议从硬件厂商官网下载对应型号的驱动**，
本仓库只作为测试与兼容性验证的参照。
