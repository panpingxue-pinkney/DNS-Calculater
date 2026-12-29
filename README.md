DNS 异构进制计算器 · 演示集合
DNS Heterogeneous Numeral System — Interactive Demos
> 中英双语 · Bilingual (中文 / English)
>
> 本仓库是 DNS（Dissipative Numeral System，耗散数制）相关工作的交互演示集合，可直接通过 GitHub Pages 部署为在线计算器。
>
> This repository is the interactive demo collection for DNS (Dissipative Numeral System) research. It can be deployed directly via GitHub Pages as an online calculator.
[门户页 / Portal] 提供三个演示入口：
The portal page provides three demos:
编号 / No.	演示 / Demo	页面 / Page
Demo 01	DNS 有成本的异构进制计算演示（线性） · Cost-aware heterogeneous base, linear	`dns_calculator.html`
Demo 02	DNS 有成本的异构分叉进制计算演示（分叉 + L3+ 线性尾链） · Cost-aware branching base (branching + L3+ linear tail)	`dns_tree_extended.html`
Demo 03	DNS 有成本有损耗的异构进制计算演示（双账本 + 显式“仓”） · Cost-aware dissipative base (dual ledger + explicit warehouse)	`dns_dissipation_calculator_v5.html`
---
目录 / Table of Contents
中文说明
English Guide
部署方法 / Deployment
作者 / Author
相关文献 / References
---
中文说明
三个演示分别展示什么
Demo 01 · 线性异构进制
每一阶可独立设定 建制（门槛） 与 额外成本
展示零值、亚临界、潜伏态、活跃态与进位跃迁
支持“结构优先 / 标准除法 / 高层优先”三种策略
转换结果带反向还原验证
Demo 02 · 分叉异构进制
三层树状嵌套分叉：`L0 → L1(1~3叉) → L2(0~3叉)`
`L3+` 为单节点线性尾链，保留建制与成本，支持自动扩层
支持两种同组进位策略：
规则 1：同组齐备齐进
规则 2：同组按序锁定，齐完后解锁
直观展示分叉计数在资源汇聚与层级扩展中的行为
Demo 03 · 耗散双账本
双账本：名义总量 `A` 恒定，可利用量 `U` 递减
显式“仓”闭环：出仓/入仓无损耗
进位损耗 `c1`、退位损耗 `c2`
一键全部进位 ↔ 一键全部退位，循环演示不可逆耗散
始终校验 `U + 累计损耗 = A`
> 说明：分叉计数（Demo 02）在既有预印本中未作深入展开，本演示以案例形式首次展示其行为，供直观观察与讨论。
---
English Guide
What Each Demo Shows
Demo 01 · Linear Heterogeneous Base
Each level has its own independently configurable threshold (formation) and extra cost
Demonstrates zero value, sub-critical, latent, active states and carry transitions
Supports three strategies: "structure-first / standard division / high-level-first"
Conversion results include a reverse reconstruction check
Demo 02 · Branching Heterogeneous Base
Three-level nested branching tree: `L0 → L1(1~3 branches) → L2(0~3 branches)`
`L3+` is a single-node linear tail chain that keeps threshold and cost, with auto level expansion
Supports two same-group carry strategies:
Rule 1: group carries only when fully ready
Rule 2: group locks in order, unlocks after completion
Visually shows how branching counting behaves in resource aggregation and level expansion
Demo 03 · Dissipative Dual-Ledger
Dual ledger: nominal total `A` is constant, usable amount `U` decreases
Explicit "warehouse" loop: withdrawal/deposit is lossless
Carry loss `c1`, un-carry loss `c2`
One-click carry-all ↔ one-click un-carry-all, looping to show irreversible dissipation
Always validates `U + accumulated loss = A`
> Note: branching counting (Demo 02) was not elaborated in prior preprints. This demo presents its behavior as a case study for the first time, for direct observation and discussion.
---
部署方法 / Deployment
本仓库为纯静态站点（HTML / CSS / JavaScript），可直接用 GitHub Pages 部署。
This is a pure static site (HTML / CSS / JavaScript), deployable directly with GitHub Pages.
将三个 HTML 文件与门户页置于仓库根目录。
Place the three HTML files and the portal page in the repository root.
打开仓库 Settings → Pages。
Open repository Settings → Pages.
Source 选择 `Deploy from a branch`，Branch 选择 `main`（或你的默认分支），目录选 `/ (root)`，保存。
Set Source to Deploy from a branch, Branch to main (or your default branch), folder to /(root), then Save.
稍等片刻，访问 Pages 给出的地址即可打开门户页。
Wait a moment and open the Pages URL to load the portal page.
---
作者 / Author
Feiyue Pan（Pinkney Pan / 平靴） · Independent Researcher
ORCID: https://orcid.org/0009-0009-1345-8487
GitHub: https://github.com/panpingxue-pinkney
---
相关文献 / References
本演示集合是 DNS（Dissipative Numeral System，耗散数制）相关工作的交互展示部分。原理与形式化框架请参考以下文献：
These demos are the interactive part of the DNS (Dissipative Numeral System) work. For the principles and formal framework, see:
Dissipative Numeral System, Paper 0: Axiomatic Foundations — A Formal Framework for Resource-Conscious Number Systems
https://zenodo.org/records/25692186
Origins and Ancillary Sources of the Soft-Hard Algebra (SHA) Program: A Consolidated Reference to Prior Frameworks
https://zenodo.org/records/21981201
