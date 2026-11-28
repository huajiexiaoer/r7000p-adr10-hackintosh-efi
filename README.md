# 联想拯救者 R7000P 2025 · macOS 26.7.3 黑苹果 EFI

![macOS](https://img.shields.io/badge/macOS-26.7.3%20(25G342)-black)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.9%20(DBG--109)-success)
![GPU](https://img.shields.io/badge/GPU-RTX%205070%20Laptop-76B900)
![Status](https://img.shields.io/badge/status-working-brightgreen)

一台 **Legion R7000P ADR10 / 板号 83LV** 的黑苹果配置存档。核心难点是这台机器**没有核显输出、只有 NVIDIA RTX 5070 Laptop 独显直连内屏**，最终通过 NullMoth 的非官方 NVIDIA 驱动让独显接管了内屏并拿到 Metal 4。

本仓库/本文件夹只保存 **EFI 与配置**，不含 macOS 安装镜像，不含任何 Apple 专有二进制。

---

## ⚠️ 使用前必读

**本仓库的 `config.plist` 已脱敏，SMBIOS 三项是占位符，直接拿去引导会出问题。**

| 字段 | 仓库里的值 |
|---|---|
| `SystemSerialNumber` | `C02XXXXXXXXX` |
| `MLB` | `C02XXXXXXXXXXXXXX` |
| `SystemUUID` | `00000000-0000-0000-0000-000000000000` |

使用前必须用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成一套属于你自己的 `MacBookPro16,2` 序列号，替换这三项。

- 不要在网上找别人的序列号填进去，会和别人的 Apple 账号冲突
- 原机器的真实序列号已从本仓库剔除，请尊重这一点
- 本仓库也**删除了 20 个 `config.plist.bak-*` 历史备份**，因为它们每份都含同一组真实序列号

---

## 一、这台机器的成品状态

```
Graphics/Displays:

    NVIDIA GeForce RTX 5070 Laptop GPU:
      Chipset Model: NVIDIA GeForce RTX 5070 Laptop GPU
      VRAM (Total): 8 GB
      Metal Support: Metal 4
      Displays:
        NE160QDM-NZB:
          Resolution: 2560 x 1600
          UI Looks like: 1280 x 800 @ 240.00Hz
          Main Display: Yes
          Connection Type: Internal
```

内屏、独显、Metal 全部到位，这是这套配置最值得记录的一点。

---

## 二、硬件

| 部件 | 型号 / 识别码 | 备注 |
|---|---|---|
| 机型 | Legion R7000P ADR10（R7000P 2025），板号 `83LV` | 联想拯救者 |
| CPU | AMD Ryzen 9 8945HX | Zen4，16 核 32 线程 |
| 内存 | 16 GB DDR5-5200 | |
| 独显 | NVIDIA RTX 5070 Laptop，`10DE:2D58` `REV A1` | 8 GB GDDR7，PCIe x8，VBIOS `98.06.2A.40.77` |
| 核显 | Radeon 610M | 直连模式下不参与输出 |
| 内屏 | BOE `NE160QDM-NZB`，2560x1600 | 240 Hz，`Connection Type: Internal` |
| 硬盘 | UMIS `RPJYJ1T24MML1AWY` 1 TB NVMe | 控制器 `1CC4:6C14`，PCI `0102.0` |
| 有线网卡 | Realtek `10EC:8168` | 千兆 |
| 无线网卡 | MediaTek `14C3:7925`（MT7925） | Wi-Fi 6E 芯片，本驱动只用 2.4/5G |
| 蓝牙 | 与 MT7925 同芯片（USB 挂载） | |
| 触控板 | I2C HID | |
| 键盘 | PS/2 | |

---

## 三、工作状态

| 功能 | 状态 | 说明 |
|---|---|---|
| 开机 / 引导 | ✅ | OpenCore 1.0.9 |
| 内屏显示 | ✅ | 2560x1600 @240 Hz，由独显输出 |
| 图形加速（Metal） | ✅ | Metal 4 |
| 有线网络 | ✅ | RealtekRTL8111 |
| Wi-Fi | ✅ | WTLWireless，系统原生 Wi-Fi 菜单 |
| 蓝牙 | ✅ | 可连设备；长期稳定性未长时间观察 |
| 音频 | ✅ | 需在声音输出里选 `Analog 2.0+HP/2.0`，默认的 `Internal Analog` 是静音的 |
| 触控板 | ✅ | 手势、多指正常 |
| 键盘 | ✅ | 含亮度键；**小键盘指示灯不亮**（见已知问题 12） |
| 内置盘识别 | ✅ | 不再显示为橙色外接盘 |
| 睡眠 / 休眠 | ❌ | 已用 `sudo pmset -a disablesleep 1` 彻底禁用，**合盖也不睡**，装包会发热 |
| 屏幕亮度调节 | ❌ | 驱动侧缺陷，按键能把值写进 NVRAM 但作用不到面板，调的时候会闪 |
| AirDrop / 接力 / 随航 | ❌ | 驱动不创建 `awdl0` 接口，没有 AWDL 就没有 AirDrop（WTLWireless issue #8） |
| WPA3 / 802.1X | ❌ | 驱动只支持 open 和 WPA2-PSK |
| 电池电量显示 | ✅ | 实测读数准确 |
| OpenCore 图形选择界面 | ✅ | 实测可用，OpenCanopy + GoldenGate 主题正常显示 |

> 状态定义：✅ 实测通过　⚠️ 已配置未验证 / 有保留　❌ 不可用
---

## 四、系统与引导环境

| 项目 | 值 |
|---|---|
| macOS | 26.7.3（build `25G342`） |
| OpenCore | `DBG-109-2026-11-10`（1.0.9） |
| SMBIOS | `MacBookPro16,2`（仓库内为占位符，需自行用 GenSMBIOS 生成） |
| SecureBootModel | `Disabled` |
| Vault | `Optional` |
| SIP | `csr-active-config = 0x0A43`（部分关闭） |
| 启动选择界面 | `PickerMode = External`，`PickerVariant = Auto`，`Timeout = 5` |
| 显卡驱动 | NullMoth NVIDIA 驱动 3.1（1401 Mac 3.1 安装器） |

---

## 五、BIOS 必须这么设

| 项目 | 设置 |
|---|---|
| 显卡模式 | **独显直连（dGPU only）**，不要 Hybrid |
| Above 4G Decoding | 开 |
| CSM | 关 |
| Secure Boot | 关 |
| Re-Size BAR | **不需要**。本机 BIOS 也没有这个选项。BAR 由驱动在 macOS 启动后自行设定 |

⚠️ 不要用 `ResizeGpuBars` / `ResizeAppleGpuBars` 这两个参数去"补" BAR，保持安装器给的原值即可。
⚠️ 不要在 Hybrid 模式下把 macOS 设成唯一启动项，容易进不去。

---

## 六、boot-args

```
revpatch=sbvmm,cpuname slide=98 nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0 mtkfe=native mtknativeif=1 -nvrmnopm
```

| 参数 | 作用 |
|---|---|
| `slide=98` | 本机可用的 KASLR 偏移，**不要改** |
| `revpatch=sbvmm,cpuname` | RestrictEvents：屏蔽机型/CPU 名称不匹配的系统提示 |
| `nvfb=1` `nvaccel=1` `nvfbheads=4` | NullMoth 驱动：启用帧缓冲与图形加速、显示头数量 |
| `-nvkmsnosmooth` | NullMoth 驱动参数，保持默认 |
| `amfi_get_out_of_my_way=0x1` `amfi=0x80` | 配合 AMFIPass 放行第三方驱动签名 |
| `ipc_control_port_options=0` | AMFI 相关，保持默认 |
| `mtkfe=native mtknativeif=1` | WTLWireless：让 Wi-Fi 走原生菜单前端（缺这两项时驱动只当以太网用，Wi-Fi 菜单一直空转） |
| `-nvrmnopm` | NVRM 不进电源树，驱动完全不参与睡眠（配合 `sudo pmset -a disablesleep 1` 用） |

`-v`（啰嗦模式）当前**已关闭**，系统能正常进桌面。需要看启动日志时自己在末尾加一个 `-v`。
`-vi2c-force-polling` 当前**已去掉**，触控板走正常中断模式。

---

## 七、EFI 结构

```
EFI/
├─ BOOT/
│   └─ BOOTx64.efi              # OpenCore 的引导入口
├─ OC/
│   ├─ OpenCore.efi
│   ├─ config.plist             # 51,490 字节
│   ├─ ACPI/                    # 5 个 SSDT
│   ├─ Drivers/                 # OpenRuntime / OpenHfsPlus / OpenCanopy
│   ├─ Kexts/                   # 19 个 kext
│   ├─ Resources/               # 58 个文件，GoldenGate 主题
│   └─ Tools/
│       └─ NullMothSafe.efi     # 菜单里的两个驱动自救入口
└─ (无其它)
```

统计：**153 个文件，14.15 MB**，与 U 盘、桌面备份三处逐文件哈希一致。
---

## 八、Kext 清单（19 个，共 25 条加载项）

加载顺序有讲究，**不要随意调整**：Lilu 必须第一，VirtualSMC 之后才是电池等依赖它的驱动，WTLWireless 主驱动必须在其 Native 菜单项之前。

| # | Kext | 版本 | 作用 |
|---|---|---|---|
| 0 | Lilu | 1.7.3 | 内核补丁框架，一切的前提 |
| 1 | ForgedInvariant | 1.5.0 | 修正 TSC / CPUID 不变量，AMD 平台必需 |
| 2 | AppleMCEReporterDisabler | 1.2 | 关闭 AppleMCEReporter，避免 MCE 相关报错 |
| 3 | RTL812xLucy | 1.1.302 | Realtek 2.5G 网卡（8125/8126）。本机是 8168，实际由下面那个驱动 |
| 4 | USBToolBox | 1.2.0 | USB 端口映射框架 |
| 5 | VoodooPS2Controller | 2.3.8 | PS/2 键盘/鼠标控制器 |
| 6 | VoodooI2C › Services | 2.9.1 | I2C 总线框架（服务层） |
| 7 | VoodooI2C › GPIO | 2.9.1 | I2C GPIO 中断 |
| 8 | VoodooI2C › Input | 2.9.1 | 输入事件转发 |
| 9 | VirtualSMC | 1.3.9 | SMC 模拟，系统"心跳" |
| 10 | NVMeFix | 1.1.4 | NVMe 电源管理兼容 |
| 11 | RestrictEvents | 1.1.7 | 屏蔽机型/CPU 名称提示（`revpatch`） |
| 12 | RealtekRTL8111 | 2.4.2 | 千兆有线网卡（本机 8168） |
| 13 | UTBDefault | 1.0 | 默认 USB 端口映射数据 |
| 14 | VoodooI2C | 2.9.1 | I2C 触控板主驱动 |
| 15 | VoodooPS2 › Keyboard | 2.3.8 | 键盘部分单独加载 |
| 16 | SMCBatteryManager | 1.3.9 | 电池读数 |
| 17 | VoodooI2CHID | 1 | 触控板 HID 协议 |
| 18 | AMFIPass | 1.4.1 | 放行第三方驱动，配合 `amfi` 参数 |
| 19 | WTLWireless | 0.15.0 | MT7925 Wi-Fi 主驱动 |
| 20 | WTLWireless › Native | 0.15.0 | Wi-Fi 原生菜单（`MinKernel 25.0.0` / `MaxKernel 25.99.99`） |
| 21 | BlueToolFixup | 2.7.2 | 蓝牙协议修复，必须最先加载 |
| 22 | LegionBtFix | 0.3.0 | 联想机型蓝牙补丁 |
| 23 | WTLWireless › Bt | 0.15.0 | 蓝牙固件加载器（`MinKernel 21.0.0`） |
| 24 | BrightnessKeys | 1.0.3 | 亮度快捷键 |

### IONDRVSupport 与 AMFIPass 的特殊状态

- `IONDRVSupport` 在 `Kernel/Block` 里设为 **排除（Exclude）** 且 `Enabled = true`。这是 NullMoth 驱动能接管显卡的关键之一。
- `AMFIPass` 启用，配合 boot-args 的 `amfi` 两项。**关掉它会导致驱动不加载。**

---

## 九、ACPI

| SSDT | 作用 |
|---|---|
| `SSDT-EC.aml` | 伪造 EC（嵌入式控制器） |
| `SSDT-PLUG-ALT.aml` | CPU 电源管理注入 |
| `SSDT-USB-Reset.aml` | USB 复位 |
| `SSDT-USBX.aml` | USB 供电参数 |
| `SSDT-XOSI.aml` | 操作系统判断兼容 |

没有做 USB 端口 `_UPC` 补丁 —— 这也是蓝牙"能起来但可能不稳"的潜在原因之一（蓝牙所在 USB 口在联想固件里常被标为不可连接）。

---

## 十、安装思路（回顾）

1. **准备 U 盘**：FAT32，放进 `EFI`（本包 01 那份安装态配置）+ macOS 26 安装器。
2. **BIOS**：按第五节设置，尤其独显直连 + Above 4G 开 + CSM 关。
3. **装系统**：OpenCore 引导，正常安装到内置 NVMe。
4. **装显卡驱动**：用 1401 Mac 安装器（当时是 3.0，现已升级到 3.1）。先 dry run（会打印 CHECK PASS），再正式安装，日志出现 `driver ok installed` 即为成功。
5. **把 config 切换成"驱动后"状态**：这一步最容易漏 —— 驱动装在 `/Library` 后，config 不能停在安装态，必须补上 `nvfb / nvaccel / nvfbheads` 等参数、把 `IONDRVSupport` 改成排除、启用 `AMFIPass`。**这步不做，驱动装了也只会是 headless，屏幕仍然是固件帧缓冲。**
6. **重装 EFI 到内置 ESP**：让机器脱离 U 盘启动。

第 5 步是这台机器"卡了很久"的真正原因，值得单独记一笔。
---

## 十一、已知问题

### 1. OpenCore 菜单键盘完全无响应（未根治）

BIOS 层键盘正常，进到 OC 选择界面后任何键都没反应（方向键、回车都不响应）。
已排查：换 PS/2 驱动、调 `KeySupport`、加长 `Timeout`、整体回退 EFI、读启动日志——日志显示 OC 本身活着、计时器正常、菜单期零按键事件；且已确认相关变量不在 U 盘 EFI 里。

目前绕过办法：**隐藏 Windows 启动项 + `Timeout = 5` 自动进 macOS**。
进 Windows 的办法：**开机按 F12，选 Windows Boot Manager**（不经过 OC 菜单，不受该问题影响）。

### 2. 不能睡眠

Wi-Fi 与蓝牙驱动都不处理睡眠唤醒。合盖/休眠可能直接黑屏或掉设备。**建议关机。**

### 3. 触控板没有 Windows 那样的"轻点拖动"

macOS 默认没有"点按拖动"。要开：系统设置 → 辅助功能 → 指针控制 → 触控板选项 → 勾选"使用触控板拖移" → 选"三指拖移"。

### 4. 音频默认静音

必须手动在"声音"里把输出改成 `Analog 2.0+HP/2.0`。默认的 `Internal Analog` 没有声音，这是仓库文档写明的。

### 5. 桌面出现橙色外接盘图标

已经通过给 NVMe 控制器注入 `built-in` 解决。如果哪次重置后又出现：Finder → 设置 → 通用 → 取消勾选"外接磁盘"即可临时隐藏。

### 6. Wi-Fi 能力受限（驱动本身）

只支持 open / WPA2-PSK；不支持 WPA3、不支持 802.11ax/EHT；5 GHz 最高 80 MHz（约 866 Mbps）；无漫游；无 AirDrop / 接力 / 随航。

### 7. 蓝牙可能不稳

驱动只负责加载固件，之后交给系统的 `bluetoothd`。另外蓝牙所在 USB 端口在联想固件里常被标记为不可连接，本机没有补 `_UPC`，这是潜在不稳定来源。
实测 `bluetoothd` 崩过一次（`ExcUserFault_bluetoothd-2026-11-29-021826.ips`），崩后自动重启，蓝牙功能恢复。

### 8. 登录窗口黑屏闪烁（已定位并绕过）

**现象**：开机到输密码界面、以及输完密码进桌面后，屏幕约每 10～20 秒黑一次，每次黑 2～3 秒。

**定位过程**：
1. 驱动五个组件 3.1 全部正常加载，`DiagnosticReports` 里**没有** WindowServer / loginwindow / SecurityAgent 崩溃 → 排除崩溃循环
2. `pmset -g log` 抓到确切成对记录：`Display is turned off` → 2～3 秒后 `Display is turned on`
3. `log show` 里对应：`NVRM-fb: display sleep: head 0 off -> ok` / `display wake: head 0 ... -> ok (rc 0)` → **驱动每次都成功，只是响应慢（386～412 ms）**
4. `powerd` 日志出现 `Received kIOMessageSystemWillSleep`，但 `Sleep/Wakes since boot: 0` → 系统反复尝试睡眠、每次都被打断，从未真睡成
5. 唤醒来源：`Wake from Normal Sleep : due to GPP4 XHC2/HID Activity` → USB 控制器经 GPP4 这个 GPE 反复唤醒

**尝试过但无效**：关掉蓝牙鼠标、`sudo pmset -a displaysleep 0 halfdim 0 powernap 0 womp 0`（`displaysleep` 设 0 后照样闪，说明不是空闲关屏）

**有效方案**：
```
sudo pmset -a disablesleep 1
```
这是 macOS 隐藏设置，直接禁用整个睡眠机制。执行后闪烁消失。
**代价**：合盖也不睡，装包会热、会费电。恢复：`sudo pmset -a disablesleep 0`。
**注意**：`disablesleep` 属于电源管理设置，正常重启会保留；但**重装系统后需要重新执行**。

### 9. 触控板偶发开机不识别

**现象**：某次开机后触控板完全无反应，重启可恢复。

**定位**：`kmutil showloaded` 四条驱动全在，`ioreg` 里 `AppleMultitouchDevice`、`VoodooI2CPrecisionTouchpadHIDEventDriver` 都在，但 `VoodooI2CACPIController` 显示：

```
active, busy 0 (12766 ms)
```

初始化花了 12.7 秒（正常应为几百毫秒量级），判定为 GPIO 中断配置超时，设备被枚举出来但发不出事件。

**兜底方案**：若重启后仍不恢复，在 boot-args 里加回 `-vi2c-force-polling`，放弃中断模式改轮询。代价是响应略钝、偶有串点。

### 10. 亮度不可调，调的时候屏幕闪

按键能把值写进 NVRAM，可验证：

```
nvram -p | grep -i nullmoth      # nullmoth-backlight %02%ff%ff → 调一次变成 %02!%b5
```

值确实变了（`02 FF FF` → `02 21 B5`），说明指令进了驱动并被写入，但**没有作用到面板背光**。日志里背光逻辑值长期是 `logical=0/65535`，硬件只给 5%。判定为驱动侧背光实现缺陷，改配置无解，等上游修。

### 11. 关机不利索

`/Library/Logs/DiagnosticReports` 里有多份 `shutdown_stall_*.shutdownStall`（02:40、02:36、01:54、…），关机时会卡一段时间才断电。目前不影响使用，先记录。

### 12. 小键盘指示灯不亮

按 NumLock 键，小键盘上的指示灯不亮（按键本身功能正常）。

macOS 没有 NumLock 这个键语义，Apple 键盘也不带小键盘指示灯，键盘 LED 由固件和 PS/2 协议层的 LED 命令驱动。本机键盘走 VoodooPS2Controller，**它是否会下发 NumLock 的 LED 指令，我这边没有验证过，不确定能不能修**。目前只在文档里记录现象，未做任何尝试。

---

## 十二、仓库结构

```
.
├─ README.md
├─ LICENSE                       # MIT
├─ .gitignore
└─ EFI/
   ├─ BOOT/
   │  └─ BOOTx64.efi             # OpenCore 引导入口
   └─ OC/
      ├─ OpenCore.efi
      ├─ config.plist            # 已脱敏，SMBIOS 为占位符
      ├─ ACPI/                   # 5 个 SSDT
      ├─ Drivers/                # OpenRuntime / OpenHfsPlus / OpenCanopy
      ├─ Kexts/                  # 19 个 kext
      ├─ Resources/              # GoldenGate 主题，58 个文件
      └─ Tools/
         └─ NullMothSafe.efi     # 菜单里的两个驱动自救入口
```

统计：**EFI 内 136 个文件，整仓库 137 个文件 / 13.26 MB**。

已从仓库剔除的内容（都在原机备份里，不属于公开资产）：

| 排除项 | 原因 |
|---|---|
| 20 个 `config.plist.bak-*` / `config.plist.before-*` | 每份都含原机真实序列号 |
| `BOOTx64.efi.win` | 原机器的 Windows 引导备份，与本配置无关 |
| `.contentVisibility` | 原机为绕开 OC 键盘问题做的本机改动，别人不该继承 |

config.plist 参考哈希（脱敏后版本为 `67A36A14…C20818F`，替换 SMBIOS 后自然会变）：
```
以你自己仓库里实际文件的 SHA256 为准
```

---

## 十三、出问题怎么退

| 情况 | 做法 |
|---|---|
| 装了驱动进不去 | OC 菜单选 `1401: Remove NVIDIA driver` |
| OC 菜单都进不去 / 黑屏 | 进 macOS Recovery，终端执行 `nvram 7C436110-AB2A-4BBB-A880-FE41995C9F82:nullmoth-remove=1`，重启后驱动会被移除 |
| 想手动卸载驱动 | `sudo ./uninstall.sh /Library/NullMoth/backup-20261129-023512.sjAMQB`（3.1 装的快照，执行后回到 3.0 状态） |
| 想恢复睡眠 | `sudo pmset -a disablesleep 0` |
| 想恢复自动关屏 | `sudo pmset -a displaysleep 30 halfdim 1`（注意：恢复后闪烁可能复发） |
| config 改坏了 | 从本仓库重新取 `EFI/OC/config.plist`，再填回你自己的 SMBIOS |
| 想从头看一遍 | 本 README 第五节（BIOS）和第六节（boot-args）是最容易踩坑的地方 |

---

## 十四、更新记录

**2026-11-28**
- 换用参考仓库 EFI 本体后一次进入系统（此前长期卡 PCI 枚举 / panic）
- 用 1401 Mac 3.0 装 NullMoth 驱动，`driver ok installed`
- 驱动加载但不接管显示：`0 connected display(s)`、`kapiInit failed`、`MetalPluginName withheld`

**2026-11-29**
- config 从"安装态"改回"驱动后"状态 → 越过卡了 5 分钟的 `placing BAR1 8192 MB`
- 内屏点亮：2560x1600 @240 Hz，Metal 4，独显接管 ✅
- Wi-Fi 原生菜单：补 `WTLWirelessNative` 条目 + `mtkfe=native mtknativeif=1` ✅
- 蓝牙：启用 BlueToolFixup / LegionBtFix / WTLWirelessBt 三条目 ✅
- 触控板：去掉 `-vi2c-force-polling` ✅
- 内置盘：注入 `built-in`，橙色外接图标消失 ✅
- 图形选择界面：加 `OpenCanopy.efi` + GoldenGate 主题
- EFI 同步到内置硬盘 ESP，`BOOTx64.efi` 换为 OC 版本（原版备份为 `.win`）
- 打包本备份
- 驱动升级到 **3.1**（1401 app 内点 `Download Driver`，日志 `ok install record written to /Library/NullMoth/state`）
- 加 `-nvrmnopm`，三处同步（ESP / U 盘 / 桌面）
- 定位并绕过登录阶段黑屏闪烁 → `sudo pmset -a disablesleep 1`
- 记录：触控板偶发不识别、亮度不可调（驱动缺陷）、AirDrop 无 AWDL、关机 stall
- 重新全量备份 OC 到 U 盘与桌面，三处 153 文件 / 14.15 MB 哈希一致
- 实测验证：**OpenCore 图形选择界面可用**（OpenCanopy + GoldenGate 主题正常显示）
- 实测验证：**电池电量显示准确**
- 实测发现：小键盘指示灯不亮（已记为问题 12）

---

## 十五、致谢

- [HJQI1001/r9000p-macos26-efi](https://github.com/HJQI1001/r9000p-macos26-efi) —— 本配置的 EFI 基础与大部分文档
- NullMoth —— 非官方 NVIDIA macOS 驱动，让这台机器的独显能真正干活
- WTLWireless（watchthelight-labs）—— MT7925 Wi-Fi / 蓝牙驱动
- Acidanthera —— OpenCore、Lilu、VirtualSMC、VoodooPS2 等基础设施
- 1401 团队 —— 打包的安装器与驱动安装工具

## 十六、免责声明

本配置仅用于个人学习与研究。黑苹果违反 Apple 最终用户许可协议，使用风险自负。
本包不包含 macOS 安装镜像、不包含 NVIDIA 驱动安装包、不包含任何 Apple 专有二进制。
第三方组件版权与许可归各自作者所有。