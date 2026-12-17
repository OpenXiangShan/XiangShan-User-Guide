---
file_authors_:
- ChengGuanghui <wissycgh@gmail.com> 
---

# 调试 {#sec:debug}

本章是昆明湖的调试模块的设计文档。昆明湖 debug 兼容 RISC-V Debug V0.13 手册标准。对外调试接口支持
JTAG。调试接口是软件与处理器交互的通道。用户可以通过调试接口获取CPU的状态，包括寄存器和存储器内容，以及其他片上设备的信息。支持程序下载。

## Debug Module
如下图所示。昆明湖的 debug 工作是由调试软件（GDB）、调试代理服务程序(openocd)、调试器(debug module
wrapper)等组件一起配合完成的， 其中调试器包括 JtagDTM， DMI， DM。 调试接口在整个 CPU 调试环境中的位置如下图所示。
其中，调试软件和调试代理服务程序通过网络互联，调试代理服务程序与调试器通过 Jtag 仿真器连接， 调试器与 Jtag 仿真器的调试接口以 JTAG 模式通信。

![debug module](figs/debugmodule.svg "![debug module]{1}")

调试器与hart之间的连接以及时钟域关系如下图所示：

![debug2harts](figs/debug2harts.svg "![debug2harts]{1}")

当前昆明湖debug module实现的情况如下：

* 支持从第一条指令开始的调试，在 cpu 复位之后进入调试模式。
* 支持单步调试。
* 支持软断点(ebreak 指令)、硬断点（trigger）和内存断点（trigger）。
* 支持读写CSR和内存，支持 progbuf 和 sysbus 两种访存方式。

## DMI 寄存器

DMI（Debug Module Interface）用于调试器访问 Debug Module 的控制、状态、抽象命令及系统总线访问寄存器。下表中的地址是
**DMI 寄存器地址**，不是处理器 CSR 地址，也不是系统总线上的字节地址；DMI 转换为内部 TileLink 访问时，寄存器地址左移 2 位。

### 配置与实现范围

DMI 寄存器的数量、有效字段及可选功能与 Debug Module 的生成配置有关，不能仅根据 RISC-V Debug
规范中的寄存器地址列表判断硬件是否实现。下面按本文采用的默认配置列举，并以单 hart、48 位系统总线地址的实现为基准；其他集成配置应以实际生成的 RTL
和能力寄存器读回值为准。这里的默认配置是本文的集成基线，不是 `DebugModuleParams` 类中所有参数的原始默认值。

```scala
DebugModuleParams(
  nAbstractDataWords = 2,
  maxSupportedSBAccess = 64,
  hasBusMaster = true,
  baseAddress = 0x38020000L,
  nScratch = 2,
  crossingHasSafeReset = false,
  hasHartResets = true
)
```

未显式覆盖、但与下表相关的参数默认值为：

| 参数                    | 默认值     | 影响                                            |
| --------------------- | ------- | --------------------------------------------- |
| `nDMIAddrSize`        | `7`     | DMI 地址位宽                                      |
| `nProgramBufferWords` | `16`    | Program Buffer 包含 16 个 32 位寄存器                |
| `supportHartArray`    | `true`  | 多 hart 时允许 hart 数组选择；实际是否生成窗口字段还取决于 hart 数量   |
| `nHaltGroups`         | `1`     | halt-group 配置数量；实际启用还要求 hart 数量大于 1 或存在外部触发接口 |
| `nExtTriggers`        | `0`     | 默认不生成外部触发握手接口                                 |
| `hasAuthentication`   | `false` | 不生成有效的 `authdata` 寄存器                         |

单 hart 数量和 48 位系统总线地址宽度是本表的集成条件，不由上面的参数列表单独决定。`maxSupportedSBAccess = 64`
表示最大系统总线**数据访问宽度**为 64 位，不表示地址宽度为 64 位。`nExtTriggers` 是 Debug Module
的外部触发握手接口数量，不是 hart 内 Trigger Module 的断点触发器数量。

### 寄存器列表

| DMI 地址      | 名称                        | 本文默认配置下的实现情况                                                                             |
| ----------- | ------------------------- | ---------------------------------------------------------------------------------------- |
| `0x04–0x0f` | `data0–data11`            | 实现 `data0–data1`，其余无有效映射；`abstractcs.datacount = 2`                                      |
| `0x10`      | `dmcontrol`               | 实现，Debug Module 控制及 hart 选择；字段有效范围取决于 hart 配置                                            |
| `0x11`      | `dmstatus`                | 实现，Debug Module 及所选 hart 状态                                                              |
| `0x12`      | `hartinfo`                | 地址保留在映射中；当前 Debug 基地址非零，字段均读回 0                                                          |
| `0x13`      | `haltsum1`                | 实现；当前单 hart 配置只有 bit 0 可能非零                                                              |
| `0x14`      | `hawindowsel`             | 当前单 hart 配置无有效字段；启用 hart 数组且 hart 数量大于 32 时生成                                            |
| `0x15`      | `hawindow`                | 当前单 hart 配置无有效字段；启用 hart 数组且 hart 数量大于 1 时生成                                             |
| `0x16`      | `abstractcs`              | 实现，抽象命令控制与状态；`datacount = 2`，`progbufsize = 16`                                          |
| `0x17`      | `command`                 | 实现，抽象命令寄存器                                                                               |
| `0x18`      | `abstractauto`            | 实现，支持 2 个 data 寄存器及 16 个 progbuf 寄存器的自动执行控制                                              |
| `0x19–0x1c` | `confstrptr0–confstrptr3` | 未实现有效配置字符串指针，`dmstatus.confstrptrvalid = 0`                                              |
| `0x1d`      | `nextdm`                  | 无有效寄存器映射                                                                                 |
| `0x1f`      | —                         | 未映射自定义寄存器                                                                                |
| `0x20–0x2f` | `progbuf0–progbuf15`      | 实现 16 个 32 位 Program Buffer 寄存器                                                          |
| `0x30`      | `authdata`                | 认证功能关闭，无有效寄存器映射                                                                          |
| `0x32`      | `dmcs2`                   | 当前单 hart 且无外部触发接口配置下无有效映射；当（hart 数量大于 1 或 `nExtTriggers > 0`）且配置参数 `nHaltGroups > 0` 时实现 |
| `0x34`      | `haltsum2`                | 无有效寄存器映射                                                                                 |
| `0x35`      | `haltsum3`                | 无有效寄存器映射                                                                                 |
| `0x37`      | `sbaddress3`              | 当前 48 位系统总线地址配置下无有效映射                                                                    |
| `0x38`      | `sbcs`                    | 实现，系统总线访问控制与状态；支持 8、16、32、64 位访问，`sbasize = 48`                                          |
| `0x39`      | `sbaddress0`              | 实现，对应系统总线地址低 32 位                                                                        |
| `0x3a`      | `sbaddress1`              | 实现；实际对外地址高位使用其中低 16 位，对应地址 `[47:32]`                                                     |
| `0x3b`      | `sbaddress2`              | 当前地址宽度下无有效映射                                                                             |
| `0x3c`      | `sbdata0`                 | 实现，系统总线数据低 32 位                                                                          |
| `0x3d`      | `sbdata1`                 | 实现，系统总线数据高 32 位                                                                          |
| `0x3e`      | `sbdata2`                 | 当前最大 64 位访问配置下无有效映射                                                                      |
| `0x3f`      | `sbdata3`                 | 当前最大 64 位访问配置下无有效映射                                                                      |
| `0x40`      | `haltsum0`                | 实现；当前单 hart 配置只有 bit 0 可能非零                                                              |

“无有效映射”表示没有对应的有效寄存器字段，不等同于访问一定返回 DMI 错误。调试软件应结合能力字段识别实现范围，例如
`abstractcs.datacount`、`abstractcs.progbufsize`、`sbcs.sbasize` 和
`sbcs.sbaccess*`。当前 `hartinfo` 读回 0 不代表 `data0–data1` 或抽象命令功能不存在，也不能据此推断没有
scratch 寄存器。

相关 Scala 实现位于 `rocket-chip/src/main/scala/devices/debug/`：`dm_registers.scala`
定义地址和字段，`Debug.scala` 中的 `dmiNode.regmap` 决定实际映射，`SBA.scala`
根据总线地址宽度及访问能力生成系统总线访问寄存器。更改配置后，应重新核对上述映射及生成 RTL，不能直接沿用本表。

## Trigger Module
当前昆明湖 trigger module 的实现情况如下：

* 昆明湖 trigger module 当前实现的 debug 相关的 CSR 如下表所示。
* trigger 的默认配置数量是 4 (支持用户自定义配置)。
* 支持 mcontrol6 类型的指令、访存的 trigger。
* match 支持相等，大于等于，小于三种类型（向量访存当前只支持相等类型匹配）。
* 仅支持 address 匹配，不支持 data 匹配。
* 仅支持 timing = before。
* 支持一对 trigger 的 chain。
* 为了防止 trigger 的二次产生 breakpoint 的异常，支持通过 xSTATUS.xIE 控制。
* 支持H扩展的软硬件断点，watchpoint 调试手段。
* 支持原子指令的访存 trigger。

Table: 昆明湖实现的 debug 相关的 csr

| 名称                | 地址    | 读写  | 介绍                       | 复位值                 |
| ----------------- | ----- | --- | ------------------------ | ------------------- |
| Tselect           | 0x7A0 | RW  | trigger 选择寄存器            | 0X0                 |
| Tdata1(Mcontrol6) | 0x7A1 | RW  | trigger data1            | 0xF0000000000000000 |
| Tdata2            | 0x7A2 | RW  | trigger data2            | 0x0                 |
| Tinfo             | 0x7A4 | RO  | trigger info             | 0x40                |
| Dcsr              | 0x7B0 | RW  | Debug Control and Status | 0x40000003          |
| Dpc               | 0x7B1 | RW  | Debug PC                 | 0x0                 |
| Dscratch0         | 0x7B2 | RW  | Debug Scratch Register 0 | -                   |
| Dscratch1         | 0x7B3 | RW  | Debug Scratch Register 1 | -                   |
