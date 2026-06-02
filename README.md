# Spinning VTOL Prototype

本仓库用于组织 spinning VTOL 无人机原型机项目的文档、复现记录、实验数据和后续自研设计。当前项目还没有实体原型，因此第一阶段的目标不是立即发明新机型，而是让学生基于公开参考设计复现一台可调试的基准机，完成实验室调试和室外测试，再基于数据开发我们自己的新原型机。

## Start Here

建议按下面顺序阅读：

1. [技术背景](docs/technical_background.md)：理解 spinning VTOL 和普通多旋翼、Omnicopter 的区别。
2. [复现路线](docs/reproduction_plan.md)：从材料、结构、固件到第一次试飞的执行步骤。
3. [实验计划](docs/experiment_plan.md)：实验室调试、系留测试、室外测试和数据记录要求。
4. [学生任务](docs/student_tasks.md)：团队分工、里程碑和交付物。
5. [安全清单](hardware/safety_checklist.md)：所有测试前必须完成的检查。

## Project Status

| 项目项 | 当前状态 |
| --- | --- |
| 目标平台 | Spinning VTOL / Cyclone-Rotor 风格三旋翼原型 |
| 硬件状态 | 尚无本项目原型 |
| 第一阶段目标 | 参考 Nicholas Rehm 的 spinning tricopter 公开设计，复现一台基准实验机 |
| 第二阶段目标 | 完成实验室调试和室外测试，形成可重复的数据集 |
| 第三阶段目标 | 基于复现经验和测试数据，设计本实验室自研的新原型机 |
| 文档参考 | 参考 SEP-OmniCopter-2026 的仓库组织方式，但本项目技术目标不同 |

## What We Are Building

本项目关注的是一种会主动绕竖直轴旋转的 VTOL 平台。它通常由中心轮毂、三根或多根带翼型的旋转臂、臂端电机和变距机构组成。机体进入 spinning mode 后，旋转臂和翼型共同形成类似“大直径变距螺旋桨”的升力系统。

这和 Omnicopter 不完全相同：

| 对比项 | Omnicopter | Spinning VTOL |
| --- | --- | --- |
| 主要目标 | 全驱动 6 自由度力和力矩控制 | 更高效悬停、多模式 VTOL、容错和新型控制 |
| 结构逻辑 | 多个倾斜推力轴组成 6D wrench 分配矩阵 | 机体整体旋转，带翼臂产生附加升力 |
| 控制重点 | 6D 控制分配、约束优化、容错重分配 | 旋转相位、周期性推力调制、变距、模式切换 |
| 第一阶段可行路线 | 复现完整 6D 多旋翼较复杂 | 先复现公开 Cyclone-Rotor / spinning tricopter 基准机 |

## Development Strategy

项目按“先复现、再测量、后创新”的顺序推进：

| 阶段 | 目标 | 通过标准 |
| --- | --- | --- |
| Phase 0 文档和安全准备 | 建立文档、BOM、风险评估和实验审批 | 学生能按文档解释设计逻辑和测试风险 |
| Phase 1 基准机复现 | 复现公开 spinning tricopter 结构和基础固件 | 完成无桨电气测试、伺服变距测试和地面联调 |
| Phase 2 实验室调试 | 完成电机、伺服、IMU、遥控、日志和系留测试 | 可在安全架或系留状态下稳定进入低风险测试流程 |
| Phase 3 室外测试 | 验证普通三旋翼模式、旋转模式和基础方向控制 | 形成视频、日志、功耗和故障记录 |
| Phase 4 数据建模 | 建立旋转速度、升力、功耗、振动和漂移模型 | 得到可复现实验曲线和设计约束 |
| Phase 5 自研原型 | 设计新的结构、控制器和实验平台 | 新原型设计评审通过并进入加工 |

## Repository Layout

```text
Auto-Gyro MultiRotor Prototype/
├── README.md
├── docs/
│   ├── technical_background.md
│   ├── reproduction_plan.md
│   ├── experiment_plan.md
│   ├── student_tasks.md
│   └── references.md
├── hardware/
│   ├── bom.md
│   └── safety_checklist.md
└── experiments/
    └── logbook_template.md
```

后续硬件、CAD、固件、仿真和数据可以按下面结构补充：

```text
hardware/cad/
hardware/wiring/
firmware/drehmflight/
firmware/px4_or_ardupilot_notes/
simulation/python/
simulation/matlab/
experiments/bench_tests/
experiments/tethered_tests/
experiments/outdoor_tests/
```

## Core Deliverables

学生第一阶段应至少交付：

| 交付物 | 内容 |
| --- | --- |
| 复现设计包 | BOM、CAD/打印件来源、装配照片、接线图、质量和重心记录 |
| 固件记录 | 控制器版本、修改点、混控逻辑、参数文件、传感器校准结果 |
| 实验室调试记录 | 无桨测试、伺服测试、电机方向测试、振动和温升记录 |
| 系留和室外测试记录 | 测试计划、视频、飞行日志、故障和中止原因 |
| 数据分析报告 | 悬停功耗、旋转速度、升力、漂移、控制效果和安全问题 |
| 自研方案提案 | 新结构设计目标、关键假设、风险、验证实验和预算 |

## Evaluation Metrics

| 类别 | 推荐指标 |
| --- | --- |
| 悬停效率 | 同等重量下的平均功率 W、W/N、续航估计 |
| 旋转状态 | 转速 rev/s 或 rpm、转速波动、进入和退出旋转模式时间 |
| 控制性能 | 高度误差、水平漂移、姿态/相位估计误差、控制响应延迟 |
| 结构可靠性 | 轮毂温升、轴承状态、臂根应力、振动谱、紧固件松动 |
| 电气安全 | 电流峰值、ESC 温度、电池电压下陷、失控保护是否触发 |
| 容错潜力 | 单电机降级测试、双电机失效仿真、可控降落能力 |

## Key References

参考资料集中整理在 [docs/references.md](docs/references.md)。第一阶段最重要的是：

- [SEP-OmniCopter-2026](https://github.com/ControlSystemLab-UNNC-UG/SEP-OmniCopter-2026)：参考其文档组织方式和实验路线表达方式。
- [The "Cyclone-Rotor" UFO Drone](https://hackaday.io/project/186410-the-cyclone-rotor-ufo-drone)：复现阶段的主要公开结构参考。
- [dRehmFlight](https://github.com/nickrehm/dRehmFlight)：适合教学和快速原型修改的开源 VTOL 控制器参考。

## Safety Position

本项目的 spinning mode 会让整个机体成为高速旋转部件。实验必须按“无桨、电机限幅、安全架、系留、小油门、室外隔离区”的顺序逐级推进。任何学生不得单独进行带桨测试、室外测试或故障注入测试。
