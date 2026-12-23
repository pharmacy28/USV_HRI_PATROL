# USV_HRI_PATROL Agent Rules

These rules apply to the entire repository.

## Repository roles

- `/home/cyz/USV_HRI_PATROL` is the authoritative versioned research repository.
- `platform/` is the reproducible ROS 2 / Gazebo / VRX platform representation.
- `idea/` contains research notes, mathematical frameworks, candidate designs, and research-state documentation.
- `paper/manuscript/` contains formal paper material and the canonical `references.bib`.
- `literature/` contains PDFs, the file catalog, metadata and reading evidence.
- `doc/` and `paper/references/` retain only legacy-path README pointers; do not recreate parallel workspaces there.
- `algo/` contains the Unity-implementation coverage path planning algorithm package (specification docs + Unity-free reference code). It documents the current implementation, including its known differences from CONFIRMED decisions.
- HRCS uses `~/HRI_ws` as its local runtime workspace. Resolve `src/usv_*` and `asset_lab` links to the research repository's `platform/` before editing. Check the actual installed package prefixes against the source tree. The legacy `~/vrx_ws` and `~/HRI_ws/platform` trees have separate histories.

Keep the runtime and research Git trees separate. Identify the workspace and branch a command belongs to before using it. Map legacy runtime changes to the corresponding paths in `platform/` only when relevant. Do not synchronize generated or local runtime artifacts such as `build/`, `install/`, `log/`, `.TobiiBridge/`, Whisper model weights, Unity archives, or caches.

## HRCS 协作与现场检验

- **先接续上轮。** 从现有研究决策、工程合同和最近一次可复现运行找出用户明确认可的范围、尚未认可的部分、当前断点和证据位置。用一句话说清本轮保留什么、只改什么、用户将看到什么。沿用同一平台入口、数据接口和操作台。历史运行、离线回放与独立原型各自标明用途，不拼成一次联调。
- **按操作员的顺序启动。** 本地开发检验默认让用户同时看到真实 Gazebo 世界与连接同次运行的操作员 UI。用户选择服务端模式时，仅关闭三维窗口，保留同一世界、离屏传感器、可见操作台和既定记录。确认没有另一套仿真在运行。按真实调用顺序列出工作目录、环境与构建版本、脚本和参数、各步依赖与就绪迹象、操作动作、预期和实际反馈、停止与复现方法。所选窗口未出现、数据未接通或界面只读时说明限制。只停止自己启动的进程。
- **同条件比较。** 保留已有起点与对照组。按首次确认的开始请求对齐实际时间，同时记录仿真推进与记录完整性。分清调度等待、实际艇位停留、历史重叠和复核取得的新证据。没有提交操作员报告的工程检验不得记为人工评分。把前后图、计量口径、复算方式和仍未解决的问题写回对应功能包。
- **跟踪一次真实闭环。** 在同一运行内按艇号、仿真时间和观测标识追踪「观测 → 感知 → 决策 → 规划 → 控制 → 再观测」。说明哪条量测改变了什么判断，谁持有控制权，任务如何选择，路径如何交给控制器，艇实际如何运动，以及新观测怎样进入下一轮判断。保持原计划也要能解释依据。涉及人工接管时，展示接管、释放与后续分工。任一环缺失就标出断点，不宣称完整闭环。
- **核对换艇顺序。** 人从 A 艇切换到 B 艇时，先把 A 艇交回总规划器，再解除总规划器对 B 艇的自主控制，随后由人驾驶 B 艇。交回和剥离是一次完整换驾，只发布最终权限版本，由总规划器针对剩余三艇统一重算一次。不得因临时四艇归队多触发一轮。独立交还与航线失效分别记账。分别核对规划器接收、有效指令来源、其余艇任务和换艇后的新观测。仅查看另一艇的传感器记录不改变驾驶权。
- **由用户检验。** 脚本、测试和指标用于排错、解释与比较。说明证据能证明什么、不能证明什么，必要时补充原理、改进选项及代价。功能是否完成、是否需要改进由用户亲自判断。没有明确反馈时记为待用户检验。不要自设验收门槛，也不要把技术检查结果写成用户结论。
- **保留可复现增量。** 在已有合同或研究决策中更新持久结论，在运行清单中记录前一基线、本轮差异、源码提交与未提交差异、实际安装版本、场景与配置、随机种子、命令、操作顺序、证据路径及遗留问题。区分用户反馈和建议。复现使用新运行目录，保留原始证据。复用现有索引，避免逐轮复制报告、图片或日志。
- **分开量测、观测和地图。** 传感器输出原始量测。观测端结合当时的位姿独立解算，建图端持有地图更新权。核对正观测、负观测和无有效量测三种情况。回放保留缺失与拒收原因。不能使用真值补齐在线地图。
- **分开操作和说明。** 原理和步骤随所属功能包保存，图片采用相对链接。操作台保留控制权、输入、状态、量纲、时效和告警。界面文案可以用 [hrcs-console-copy](.agents/skills/hrcs-console-copy/SKILL.md) 审阅。
- **核实 Git 与 GitHub。** 先确认真实路径、各仓库分支、远端、未提交和未跟踪内容。按授权范围分支提交本轮相关变更，逐项审查公开范围，核对 GitHub 分支和提交号。分别报告本地变更、已提交和已上传的范围。不要覆盖他人改动、推送无关历史、私有场景、凭据、参与者数据或运行产物。

## VRX rule

The VRX checkout in the selected workspace (`~/HRI_ws/src/vrx` for HRCS, `~/vrx_ws/src/vrx` for legacy runs) is an independent OSRF VRX Git repository. Do not commit project-specific changes upstream. Reproduce project-specific VRX changes through:

```text
platform/patches/vrx-humble.patch
platform/scripts/setup_vrx.sh
```

Any future VRX change must keep the pinned upstream revision, patch, setup script, build, and runtime behavior consistent.

## Required reading

Before research-sensitive work, read the relevant parts of:

```text
README.md
platform/README.md
platform/docs/工作环境交接说明.md
idea/研究决策状态.md
idea/人机协同USV覆盖搜索_研究备忘录.md
idea/单静止目标_多WAMV传感器融合与路径规划框架.md
```

For HRCS, also read `platform/docs/hrcs_current_contract.md` and the runtime `README_START.md` when available. Check which files are actually versioned in the current checkout.

The older idea documents contain historical and candidate material. They are not automatically final research decisions. When they conflict with `idea/研究决策状态.md`, the explicit status in `idea/研究决策状态.md` takes precedence.

## Scientific discipline

- Never silently resolve an `OPEN` research question.
- Never introduce arbitrary scientific parameters merely to make an implementation work.
- Important parameters must eventually be justified by physics, sensor calibration, map resolution, validation data, explicit optimization, or sensitivity analysis.
- Do not change scientific definitions merely to make tests pass.
- Do not present Random Forest, K-means, Hungarian assignment, A*, or other standard components as scientific contributions merely because they are used.
- The central research hypothesis must be tested experimentally, not assumed true. Never fabricate results.

## Bayesian belief rule

Human commands, gaze, voice, joystick input, selected destinations, and predicted destinations must not directly modify target posterior belief unless a defensible probabilistic human-observation model has explicitly been introduced. Target observations require a probabilistically justified detection and missed-detection likelihood model.

## Re-clustering rule

When a human-commanded or predicted destination is treated as a fixed center:

- keep fixed centers fixed;
- include all searchable, non-obstacle free cells again in clustering;
- update only autonomous centers;
- do not merely transform previous autonomous clusters;
- do not manually remove residual search regions.

## Planning and assignment rule

Search-center generation and USV–center assignment are separate stages. The required dependency is:

```text
belief-aware clustering
→ centers
→ A* path for eligible USV–center pairs
→ path-dependent assignment cost
→ optimal assignment
```

Do not use `clustering → Euclidean/Hungarian assignment → A*` when path-dependent assignment is required. Locked human USV–destination pairs remain excluded from autonomous reassignment during the active command interval.

## Experimental and implementation rules

- Keep experimental baselines, ablations, random seeds, metrics, and statistical methods explicit.
- Record build, test, and experiment commands and outcomes for implementation work.
- Prefer small, reviewable changes.
- Do not implement candidate or open research choices as if they were confirmed requirements.
