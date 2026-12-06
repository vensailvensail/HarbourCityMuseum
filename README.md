# HarbourCityMuseum

Harbour City Museum 是香港理工大学 COMP5424 Extended Reality 第五组为 Meta Quest 3 制作的海事主题 VR 博物馆。访客可以在展厅观察潜水头盔和渔船模型，拿起钓竿体验捕鱼，再进入船舱探索驾驶台。

[观看完整导览录像（MP4）](output/recordings/HarbourCityMuseum_Full_Walkthrough.mp4)

## 参观路线

从 **First Day** 展区出发，跟随地面的蓝色波纹走向潜水头盔、钓鱼体验、渔船模型，最后依次参观四个视频展位。走进当前标记后，下一站的标记会亮起。参观时可用手柄射线指向展品，用扳机选择，也可以抓取支持交互的物件。快捷菜单提供音量调节和手柄教程重播。

## 在 Unity 中打开

1. 克隆仓库，在 Unity Hub 中选择包含 `Assets`、`Packages` 和 `ProjectSettings` 的项目根目录。
2. 使用 **Unity 2022.3.62f3** 打开，等待资源导入和脚本编译。
3. 打开主展厅场景，连接 Quest 3 与电脑的 Quest Link，确认 OpenXR 运行时已就绪，再进入 Play 模式。

| 内容 | 位置 |
| --- | --- |
| 主展厅与导览起点 | [Museum_261122_1.unity](Assets/261122/Museum_261122_1.unity) |
| 船舱 | [ShipInterior.unity](Assets/zxh_workspace/Scenes/ShipInterior.unity) |
| XR 交互、移动与桌面测试脚本 | [vensail_workspace](Assets/vensail_workspace/) |
| 钓鱼交互 | [FishingRod](Assets/wjy_workspace/Scripts/FishingRod/) |
| 开发记录与技术说明 | [Docs](Docs/) |

## 团队与技术

项目使用 Unity、C#、XR Interaction Toolkit 2.6.5 和 OpenXR Plugin 1.14.3。团队成员为 Wang Jingyi、Wan Yuhang、Chen Siyu、Zhou Xinhao、Huang Mina 和 Zhang Zhixing。

[英文贡献说明（PDF）](output/pdf/Group5_Phase4_Contribution_Confirmation_EN.pdf) · [中英双语贡献说明（PDF）](output/pdf/Group5_Phase4_Contribution_Confirmation_EN_ZH.pdf) · [原项目说明](Docs/README-original.md) · [团队仓库](https://github.com/mysticaaa/HarbourCityMuseum_Group5)
