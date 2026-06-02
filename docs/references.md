# References

本页整理第一阶段复现和第二阶段自研需要阅读的资料。阅读时请区分“结构可复现资料”“控制器参考”“新闻/科普报道”和“本项目自己的实验数据”。

## 1. Project Documentation Reference

- [ControlSystemLab-UNNC-UG/SEP-OmniCopter-2026](https://github.com/ControlSystemLab-UNNC-UG/SEP-OmniCopter-2026)

本项目参考该仓库的文档组织方式：项目入口、设计逻辑、实验路线、安全规则、评价指标和参考资料集中管理。但技术目标不同，SEP-OmniCopter-2026 是全驱动 Omnicopter，本项目是 spinning VTOL 原型机。

## 2. Main Spinning VTOL References

- [The "Cyclone-Rotor" UFO Drone](https://hackaday.io/project/186410-the-cyclone-rotor-ufo-drone)
- [Turn Drone Into A Large Propeller To Increase Hover Efficiency](https://hackaday.com/2022/07/24/turn-drone-into-a-large-propeller-to-increase-hover-efficiency/)
- [Clever Control Loop Makes This Spinning Drone Fault-Tolerant](https://hackaday.com/2022/11/09/clever-control-loop-makes-this-spinning-drone-fault-tolerant/)
- [Maxi-efficient spinning drone concept from DroneDJ](https://dronedj.com/2022/11/10/maxi-efficient-spinning-drone-concept-from-dronedjs-favorite-mad-scientist/)

这些资料说明了基准机的主要结构：三根带翼旋臂、中心同步变距伺服、臂端电机、spinning mode、相位相关推力调制，以及功耗和容错潜力。

## 3. Videos Provided by the Project Brief

- [Video 1: 7JH1_ZKV7t4](https://www.youtube.com/watch?v=7JH1_ZKV7t4)
- [Video 2: I3D559DNa04](https://www.youtube.com/watch?v=I3D559DNa04)
- [Video 3: Lg53qtmgPnY](https://www.youtube.com/watch?v=Lg53qtmgPnY)

建议学生观看时按下面问题做笔记：

| 问题 | 记录内容 |
| --- | --- |
| 结构 | 有几根臂，翼型如何固定，电机和电池如何布置 |
| 模式 | 普通三旋翼、前飞、spinning mode 如何切换 |
| 控制 | 控制器如何定义“前方”，如何按相位调制推力 |
| 数据 | 作者如何测量高度、功率、转速和效率 |
| 安全 | 哪些测试是在系留、低高度或隔离区域完成 |
| 局限 | 哪些能力还没有完全解决，例如水平位置控制、载荷和视觉 |

## 4. Flight Controller Reference

- [nickrehm/dRehmFlight](https://github.com/nickrehm/dRehmFlight)

dRehmFlight 是基于 Teensy/Arduino 的开源 VTOL 控制器参考，适合快速原型和教学。复现阶段建议优先阅读它的文档和混控代码。后续如迁移到 PX4 或 ArduPilot，需要单独记录迁移原因、控制分配变化和安全测试结果。

## 5. Commercial and IP Awareness

- [Angel Aerial Systems Trio overview](https://insideunmannedsystems.com/angel-aerial-systems-unveils-innovative-trio-airframe-at-exponential-24/)

公开资料、开源代码和开源硬件许可并不自动等于商业自由实施。若项目进入论文、比赛、专利或商业化阶段，需要由导师和学校按具体用途检查许可证、作者署名、专利和出口管制等问题。本仓库目前只把这些资料作为教学复现和研究参考。

## 6. How to Cite Internal Results

后续实验数据请按下面格式引用：

```text
Experiment ID: OUT-2026-XX-XX-01
Vehicle version: baseline-v1
Firmware version: drehmflight-mod-commit-or-date
Configuration: wing chord, arm length, propeller, battery, AUW
Main result: hover power, spin rate, altitude error, observed issue
Artifact path: experiments/outdoor_tests/...
```
