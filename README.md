# G10W1S · 三口千兆以太网交换机

**PCB V3.7 · RTL8367S · 六层经济打样版 · 嘉立创 EDA 专业版**

P1 只接外部稳压 **5 V 直流**，禁止直接接 24 V。三个网口均为非 PoE。

> **当前状态：可询价，未冻结，未放行生产。** 单板和带工艺框的拼板是同一电路的两种交货方式。5 片裸板 200 元是预算目标，不是已确认报价。

## 下载 V3.7

[可编辑工程](hardware/v3.7/G10W1S_PCB_V3.7.epro2) · [PCB 网表](hardware/v3.7/G10W1S_PCB_V3.7.enet) · [工程审查](hardware/v3.7/V3.7_工程审查.md) · [SHA-256 校验清单](hardware/v3.7/SHA256.txt)

将 `.epro2` 作为新工程导入，内含单页原理图和单板 PCB。工艺框和 MARK 只在拼板制造文件中。原生工程保留 EDA 作者元数据。

**制板只下载下面两种 ZIP 中的一种原件**，不要上传整个仓库、原始导出包或钢网包。

| 用途 | 制板文件 | 交货与计价 |
| --- | --- | --- |
| 经济打样 | [单片 Gerber](hardware/v3.7/verify/G10W1S_PCB_V3.7_Single_PCB_候选.zip) · [试算与打样说明](hardware/v3.7/V3.7_试算与打样说明.md) | 49.93 × 40.03 mm，无工艺边、无全局 MARK。按 5 片单片出货试算；先核实用券资格和实际叠层。 |
| 双面贴片 | [带 MARK 拼板 Gerber](hardware/v3.7/panel/G10W1S_PCB_V3.7_Panel.zip) · [拼板加工说明](hardware/v3.7/panel/G10W1S_PCB_V3.7_Panel.md) | 73.93 × 72.03 mm，1 框 1 件，5 框得 5 件。整框交货，不二次拼板。单独报价，不按单片券计。 |

## 加工与装配

- FR-4 六层，1.6 mm，外铜 1 oz、内铜 0.5 oz。层序 GTL → G1 → G2 → G3 → G4 → GBL。差分设计基于 JLC06161H-3313；不购买控阻服务不等于工厂保证该叠层。结构不同请先复算。
- 过孔从 303 个减至 263 个，孔径 / 外径为 0.30 / 0.45 mm。保留树脂填平、电镀盖铜；隔离区禁止补系统地。付款前确认工厂 DFM、生产稿及总价。
- 拼板正反面各 3 个 MARK，4 个工具孔、4 处实桥。整框贴片，夹具支撑 CNC 分板，不 V 割、不手掰。
- [BOM](hardware/v3.7/G10W1S_PCB_V3.7_BOM.csv) 已对照 [装配明细](hardware/v3.7/panel/G10W1S_PCB_V3.7_装配明细.csv) 核实：顶面 32、底面 98、插件 7。R99 不贴、不印锡。
- **仅限带框版**：[贴片坐标](hardware/v3.7/panel/G10W1S_PCB_V3.7_Panel_SMT.csv) 已平移，勿再偏移。开网只用 [去除 R99 的专用钢网包](hardware/v3.7/panel/G10W1S_PCB_V3.7_Panel_Stencil_R99DNP.zip)，不要直接使用制板 ZIP 的锡膏层。

![V3.7 工艺框、MARK、定位孔与 CNC 连接桥](hardware/v3.7/panel/G10W1S_PCB_V3.7_Panel.svg)

## 验证边界

- [PCB DRC](hardware/v3.7/G10W1S_PCB_V3.7_DRC.json) 通过；[单板 CAM 提网](hardware/v3.7/verify/G10W1S_PCB_V3.7_CAM物理连通.json) 未见开短路。[本地 DFM](hardware/v3.7/verify/G10W1S_PCB_V3.7_DFM.json) 仍提示双面盘中孔开窗。
- [24 对差分线复核](hardware/v3.7/V3.7_24对复核.csv) 的 276 个规则截面估值在目标范围内；另有 5 个交叉截面估值越界，18 个交接点未可靠求解。需验证三口千兆并发、长线、隔离及上电复位。
- 单页原理图未变，本版没有重跑 ERC。装配前仍需处理上一版网格及磁件属性警告，复核 DXFRM1–3 的脚序与自定义焊盘。

## 历史版本

- [V3.6](hardware/v3.6/) · [V3.6 原版说明](https://github.com/tangjkd927-byte/G10W1S/blob/6c10ed13866f51c0c45878a7f754b0329e9a3c82/README.md)
- [V3.5](hardware/v3.5/) · [V3.5 加工说明](docs/fabrication.md)

不同版本的制板包、钢网与检查报告不可混用。
