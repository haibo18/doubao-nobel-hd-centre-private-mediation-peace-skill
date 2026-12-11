# 人道主义对话中心（HD）：私人中立调解作为一种和平建设方法

- 日期 / date: 2026-12-12 04:10 (Asia/Shanghai)
- 学科 / field: Peace（和平奖轨道）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

> 诚实边界：此处「候选」是基于公开热度与影响力的选题判断，**不构成获奖预测**，
> 也不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build`
> 通过，`Topic.lean` 中的 `sorry` 不代表已完成证明。

## 研究背景

人道主义对话中心（The Centre for Humanitarian Dialogue, HD），原名亨利·杜南人道主义
对话中心（Henry Dunant Centre for Humanitarian Dialogue），是1999年8月成立于瑞士
日内瓦的独立非营利国际机构，遵循**人道、中立、独立**原则。其使命是通过对话与
**私人、低调的外交（private, discreet diplomacy）**预防、缓解和解决武装冲突：
接触官方外交难以或不愿触及的当事方，斡旋停火、谈判与包容性政治解决方案。

HD 以红十字会联合创始人、1901年首届诺贝尔和平奖共同得主亨利·杜南的人道愿景为
指引，用调解与对话减轻武装冲突造成的苦难；由独立董事会监督，资金来自各国政府与
私人慈善。

关键领导人：

- Martin Griffiths，创始执行主任（1999–2010）。
- David Harland，2011年起任执行主任（新西兰前外交官、前联合国官员）。
- Joanne Liu 博士2024年初起任基金会董事会主席，接替 Pierre Vimont 大使。

可查的调解记录（据 HD 官方来源）：

- **西班牙 / ETA（2004–2018）：** HD 低调地为解决数十年巴斯克暴力提供保密和谈支持，
  历时约15年。2018年5月3日，武装组织 ETA（Euskadi Ta Askatasuna，1959年成立）
  在 HD 日内瓦总部发表最终声明，公开宣布彻底解散全部结构、停止一切政治活动。
  ETA 半个多世纪的暴力造成800余人死亡、7000余人受伤、数千人流亡，另有约80人
  被绑架。
- **利比亚（2020）：** HD 于2020年8月斡旋达成即时停火，并促成利比亚主要各方
  重新承诺回到政治谈判。
- **菲律宾南部（2004年起）：** HD 支持2014年成功和谈，并推动建立棉兰老穆斯林
  邦萨摩洛自治区的法律获得批准。
- **黑海粮食倡议（2022）：** HD 为联合国与土耳其主导的乌俄粮食复航谈判提供咨询
  与近距离支持（辅助角色，非主导）。
- **埃塞俄比亚 / 提格雷：** HD 参与 Obasanjo 倡议的构想与起步，后续由非盟主持
  （辅助角色）。
- **塞内加尔 / 卡萨芒斯（2014年起）：** HD 管理与 MFDC 的谈判；首个派系于2023年5月
  缴械。
- **奥斯陆论坛（2003年起）：** HD 与挪威外交部合办的年度闭门会议，供调解人、冲突
  各方与专家交流。
- **印尼亚齐（1999年首个项目）：** HD 做前期接触与搭桥。正式赫尔辛基和谈由芬兰
  前总统 Martti Ahtisaari 主持，赫尔辛基谅解备忘录于2005年8月15日签署。
  Ahtisaari 获2008年诺贝尔和平奖；HD 非首席调解人，此处仅作背景说明。

非诺奖认可：2022年11月，HD 在海牙和平宫获颁**卡内基·瓦特勒和平奖**
（Carnegie Wateler Peace Prize，两年一度，授予推动国际和平的个人或机构，由荷兰
银行家 Johan Wateler 设立、卡内基基金会托管），表彰其「自1999年以来通过调解等
手段促成各方走到一起、结束冲突的记录」。HD 及其主要领导人**迄今未获诺贝尔和平奖**。

## 待解命题

朴素表述的开放问题：在官方国家或多边外交陷入僵局的情境下，一个**中立、私人、
低调的调解人能否可靠地促成包容且可持续的政治解决方案？又在哪些条件下，此类调解
能够真正超越当事方自身的承诺而持久？**

和平调解没有标准的封闭式数学表述，因此本仓库仅保留 Lean 4 占位 stub，不做
形式化断言。`Topic.lean` 中 `candidateStatement` 为 `True`，`theorem` 使用 `sorry`。

## 预期贡献

若能把私人中立调解成功的条件（信任建立、保密、接触非国家武装行为体、时机、
后续跟进与监督）提炼得更明确、并在跨案例间可比，则可改进调解实践、捐助方政策
以及棘手冲突中包容性和平进程的设计。

## 局限与风险

- 调解结果依案例而定，难以受控复现；将一项协议归因于某一位调解人存在争议。
- 部分里程碑（黑海粮食倡议、提格雷）是联合国/非盟主导进程的辅助角色，主导方
  不同，不可混淆。
- 亚齐与 Ahtisaari 的2008年诺贝尔和平奖相关；HD 在其中只是前期接触，并非主持
  谈判。
- 本仓库记录一个公开选题，不预测诺贝尔奖。
- Lean stub 未证明，云端未对 Mathlib 编译。

## 关键资料 References

1. HD — About HD（使命、领导、数十年年表）：https://hdcentre.org/about/
2. HD 官网首页（西班牙/ETA、利比亚、南菲律宾亮点）：https://www.hdcentre.org/
3. HD《HD receives Carnegie Wateler Peace Prize for track record of conflict
   mediation》（2022）：https://hdcentre.org/news/hd-receives-carnegie-wateler-peace-prize-for-track-record-of-conflict-mediation/
4. HD 2018年报（ETA 2018-05-03 最终声明）：https://hdcentre.org/wp-content/uploads/2019/06/Annual-Report-2018.pdf
5. HD 25周年 Factsheet（2024）：https://hdcentre.org/wp-content/uploads/2024/04/Factsheet-HD-2024-2-pages_Web.pdf
6. HD《Peace without justice? The Helsinki peace process in Aceh》（背景；正式和谈由
   Ahtisaari 主持）：https://www.hdcentre.org/wp-content/uploads/2016/08/56JusticeAcehfinalrevJUNE08-May-2008.pdf

## 仓库结构

- `README.md` — 中文摘要。
- `README.en.md` — 英文摘要，与中文章节逐条对齐。
- `Topic.lean` — Lean 4 开放命题占位（`sorry`，未证明）。
- `lakefile.toml`、`lean-toolchain`、`.gitignore` — 构建脚手架。
- `CHANGELOG.md` — 版本历史（中英双语）。

## 许可 License

Apache-2.0。
