# G10W1S · 三口千兆以太网交换机

**PCB V3.5 · RTL8367S · 六层板 · 嘉立创 EDA 专业版**

P1 接外部稳压 **5 V 直流**，不可直接接 24 V。三个网口均为非 PoE。四边工艺框只用于加工和贴装，不属于成品板。

> 当前状态：**样机送审版，未放行量产。** 单板 ERC、DRC 均通过；535 个引脚的原理图与 PCB 网络逐一匹配。拼板已做本地 CAM 回读，尚需板厂工程确认和样机实测。

## 从哪里开始

- **编辑设计**：下载 [V3.5 工程](hardware/v3.5/G10W1S_PCB_V3.5.epro2)，在嘉立创 EDA 专业版中按新工程导入。内含单页原理图及单板 PCB。拼板是独立的制造文件，不在单板画布上。
- **交给工厂**：先看[加工工艺与送审清单](docs/fabrication.md)，再按下表选文件。不要把 GitHub 的整个仓库压缩包当作 Gerber 上传。
- **复核设计**：查看[制造评审](hardware/v3.5/G10W1S_PCB_V3.5_制造评审.md)、[单板布局](hardware/v3.5/G10W1S_PCB_V3.5_布局.svg)和[原理图网表](hardware/v3.5/G10W1S_PCB_V3.5.enet)。

## 文件交接

| 用途 | 交付文件 | 注意事项 |
| --- | --- | --- |
| PCB 工程审核 | [带工艺框 Gerber](hardware/v3.5/G10W1S_PCB_V3.5_Panel.zip) · [阻抗询审表](hardware/v3.5/G10W1S_PCB_V3.5_阻抗询审.csv) | 每框 1 件，双面 MARK，禁止二次拼板。 |
| 贴片与插件 | [BOM](hardware/v3.5/G10W1S_PCB_V3.5_BOM.csv) · [拼板贴片坐标](hardware/v3.5/G10W1S_PCB_V3.5_Panel_SMT.csv) · [装配明细](hardware/v3.5/G10W1S_PCB_V3.5_装配明细.csv) | 130 个贴片件、7 个插件。R99 不装。 |
| 钢网 | [R99 不开孔专用钢网](hardware/v3.5/G10W1S_PCB_V3.5_Panel_Stencil_R99DNP.zip) | 不得直接用裸板包内的锡膏层开钢网。 |
| 单板对照 | [无框单板 Gerber](hardware/v3.5/G10W1S_PCB_V3.5_Gerber.zip) | 与带框文件二选一，不得混用坐标。 |

## 拼板和 MARK

![G10W1S V3.5 工艺框、定位孔、连接桥和 MARK 点](hardware/v3.5/G10W1S_PCB_V3.5_Panel.svg)

成品约 49.93 × 40.03 mm，带框约 73.93 × 72.03 mm。M1–M3 是双面光学定位点，T1–T4 是分板桥。图中编号仅作说明，不印在 MARK 上。[查看精确坐标与分板要求](hardware/v3.5/G10W1S_PCB_V3.5_Panel.md)。

## 版本与校验

[hardware/v3.5](hardware/v3.5/) 保留本次评审的 23 份原件和 [SHA-256 清单](hardware/v3.5/SHA256.txt)。校验值相对于该目录。修改设计时另建版本目录，重新输出配套的拼板、钢网、坐标及检查记录。不要混用版本。

本仓库包含可编辑设计及 EDA 原生作者元数据，按私有项目管理。对外送审仅提供对应的加工文件。
