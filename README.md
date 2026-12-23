# G10W1S · 三口千兆以太网交换机

**PCB V3.6 · RTL8367S · 六层板 · 嘉立创 EDA 专业版**

P1 只接外部稳压 **5 V 直流**，禁止直接接 24 V。三个网口均为非 PoE。

> **当前状态：工程样板送审，未放行生产。** 本版采用 JLC06161H-3313，与 V3.5 的 2116A 不同。板厂仍须确认可控阻范围、盘中孔工艺和生产稿。指定叠层与 ±10% 阻抗管控分开计价，是否免收叠层附加费以实际报价为准。

## 下载 V3.6

| 用途 | 文件 | 使用说明 |
| --- | --- | --- |
| 编辑设计 | [可编辑工程](hardware/v3.6/G10W1S_PCB_V3.6.epro2) | 在嘉立创 EDA 专业版中按新工程导入，含单页原理图和单板 PCB。 |
| 裸板下单 | [两页下单说明 PDF](hardware/v3.6/G10W1S_V3.6_嘉立创PCB下单说明.pdf) · [制板送审 ZIP](hardware/v3.6/G10W1S_V3.6_3313_CAM_Review.zip) | 下载文件原件。只把这个 ZIP 送审，包含带框 Gerber、钻孔、加工要求和两张表，无需再次压缩。 |
| 技术评审 | [终审报告](hardware/v3.6/G10W1S_PCB_V3.6_终审.md) · [工程评审包](hardware/v3.6/G10W1S_PCB_V3.6_工程评审包.zip) | 评审包内有多个压缩包，不用于自动下单。最新下单说明和送审 ZIP 请从上一行单独下载。 |
| 设计对照 | [单板 Gerber](hardware/v3.6/G10W1S_PCB_V3.6_Gerber.zip) · [带框 Gerber](hardware/v3.6/G10W1S_PCB_V3.6_Panel.zip) · [原理图网表](hardware/v3.6/G10W1S_PCB_V3.6_sch.enet) · [PCB 网表](hardware/v3.6/G10W1S_PCB_V3.6.enet) | 单板与拼板坐标不同。不要把 GitHub 的整个仓库压缩包当作 Gerber 上传。 |

## 制板与装配

1. **裸板**：FR-4 六层，1.6 mm，外层 1 oz、内层 0.5 oz，指定 JLC06161H-3313。差分目标 100 Ω ±10%，要求电测及确认生产稿。请按[板厂确认单](hardware/v3.6/G10W1S_PCB_V3.6_板厂确认单.md)核实树脂填孔、磨平、电镀盖铜及控阻例外；隔离区不得补系统地。
2. **工艺框**：一框一件，按 **73.93 × 72.03 mm** 整框计价，成品约 49.93 × 40.03 mm。保留四处实桥和双面各三个 MARK，不二次拼板、不 V 割。整框贴片后用夹具 CNC 分板。[拼板及 MARK 坐标](hardware/v3.6/G10W1S_PCB_V3.6_Panel.md)
3. **装配**：[BOM](hardware/v3.6/G10W1S_PCB_V3.6_BOM.csv) 沿用已核对的 V3.5 物料表，137 个实装位号、商城料号和型号与 [V3.6 装配明细](hardware/v3.6/G10W1S_PCB_V3.6_装配明细.csv)一致。顶面 32、底面 98、插件 7。[拼板贴片坐标](hardware/v3.6/G10W1S_PCB_V3.6_Panel_SMT.csv)已平移，不再叠加偏移。
4. **钢网**：R99 不贴、不印锡。只用 [R99 去膏专用钢网](hardware/v3.6/G10W1S_PCB_V3.6_Panel_Stencil_R99DNP.zip)，不得直接采用裸板包中的锡膏层。

![G10W1S V3.6 工艺框、定位孔、实桥和 MARK](hardware/v3.6/G10W1S_PCB_V3.6_Panel.svg)

## 验证边界

- [PCB DRC](hardware/v3.6/G10W1S_PCB_V3.6_DRC.json) 通过；[单板 CAM 提网](hardware/v3.6/G10W1S_PCB_V3.6_CAM物理连通.json)未发现开短路，535 脚连接与原理图一致。[本地 DFM](hardware/v3.6/G10W1S_PCB_V3.6_DFM.json)不能代替工厂审核。
- [严格 ERC](hardware/v3.6/G10W1S_PCB_V3.6_ERC.json) 未通过：0 错误、158 条网格警告和 1 组 DXFRM1–3 属性警告。需复核三颗磁件的自定义焊盘和脚序。
- [24 对差分线](hardware/v3.6/G10W1S_PCB_V3.6_24对差分复核.csv)的 277 个规则截面估值在目标范围内，不代表全通道实测通过。详见[控阻表](hardware/v3.6/G10W1S_PCB_V3.6_控阻询审.csv)和[例外点位](hardware/v3.6/G10W1S_PCB_V3.6_例外点位.csv)。样板需验证供电、复位、三口千兆并发、长线稳定性及隔离性能。

## 版本与校验

- [V3.6 文件目录](hardware/v3.6/) · [SHA-256 清单](hardware/v3.6/SHA256.txt)。下载后在该目录内校验原件。工程保留 EDA 原生作者元数据。
- [V3.5 历史归档](hardware/v3.5/) · [V3.5 加工说明](docs/fabrication.md) · [V3.5 校验清单](hardware/v3.5/SHA256.txt)。旧版叠层和制板文件不适用于 V3.6。
