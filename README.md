# ReleaseCalendar Pro

**Cross-Track Release Train & PMO Governance Console**  
**跨端版本列车与研发交付治理工作台**

> **Portfolio & NDA Disclaimer**: All product names (`Prism Engine`, `Nova Effects SDK`, `Orbit AI SDK`, `Pulse Global App`, `Aura Domestic App`), repository URLs, release schedules, and delivery metrics in this repository are **100% anonymized mock data** created solely for demonstrating PMO product architecture and frontend engineering.

---

## Core Capabilities / 核心功能

1. **Multi-Track Unified Overlay (多系列版本同屏叠加)**  
   Combine upstream rendering engines, midstream SDKs, and global/domestic host apps in a unified **Google Calendar / Material 3** Month Grid or **Release Train Gantt** view.
2. **Cross-Track Version Matrix & Chain Focus (跨端版本换算与交付链路聚焦)**  
   Automatically maps SDK publish milestones against downstream host app **Code Freeze** gates, computes exact handoff buffer days (`+Nd Safe` / `0d Tight` / `-Nd Conflict`), and supports one-click **Delivery Chain Focus**.
3. **Git Branch & Merge Guidance (Git 分支状态与合入向导)**  
   Classifies each release branch lifecycle (`Pre-Cut` → `main`, `Code Frozen` → `cherry-pick -x`, `Shipped` → `hotfix/*`) with one-click branch and cherry-pick command copying.
4. **Live PMO Risk Radar & Interactive Schedule Editor (PMO 风险雷达与排期联动)**  
   Detects cross-track handoff slippages and freeze-window collisions in real time. Shift any release train or edit milestone dates in the inspector drawer to verify risk resolution immediately.
5. **PMO Delivery Health & Delay Attribution (交付健康度与延期根因解耦)**  
   Visualizes `Committed Scope` vs. `Dev Ready` vs. `QA Verified`, `DoR Compliance`, `RBAC Baseline Lock`, and decoupled delay attribution (`Dev Delay` vs. `QA Capacity Bottleneck` vs. `Dependency Blocked`).
6. **Bilingual (`中文 / EN`) & Schedule Snapshots (双语切换与多格式导出)**  
   Instant UI language toggle and one-click exports to `.ics` (iCalendar), `.csv` (PMO table), and `.json` snapshots.

---

## Local Development / 本地运行

```bash
npm install
npm run dev
```

Build & lint verification:

```bash
npm run lint
npm run build
```
