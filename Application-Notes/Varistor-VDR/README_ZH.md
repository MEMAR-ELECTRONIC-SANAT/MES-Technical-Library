<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES 分隔图">
</p>

# 压敏电阻（MOV）选型与应用指南

<p align="center">
  <a href="README.md">🇮🇷 فارسی</a> |
  <a href="README_EN.md">🇬🇧 English</a> |
  <a href="README_ZH.md">🇨🇳 简体中文</a>
</p>

## 指南简介

本技术资料介绍压敏电阻，重点讲解**金属氧化物压敏电阻（MOV）**的内部结构、工作原理，以及其在瞬态过电压保护电路中的实际应用。内容面向电子工程师、电路设计人员、学生，以及需要评估保护器件的技术人员。

本资料此前发布于独立仓库 [MES-Varistor-Guide](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Varistor-Guide)。现在，相关文档、图片、PDF 文件及 MES 图形资源已统一整理到 MES 技术资料库中。

## 指南内容

1. 压敏电阻的定义及其电路保护作用
2. MOV 的结构，以及氧化锌（ZnO）晶粒和晶界的物理机制
3. 电压–电流（V–I）特性曲线及工作区域
4. 重要数据手册参数及其解读方法
5. MOV、TVS 二极管和气体放电管（GDT）的比较
6. 典型应用与保护电路设计
7. 关键选型指标：最大连续工作电压、箝位电压、浪涌电流和能量承受能力
8. 市电应用中的实际选型示例
9. 常见直流电压及 380 V 三相系统的型号参考
10. 总结、术语表与安全注意事项

## 文档下载

- 📘 [下载波斯语版压敏电阻指南 — PDF，版本 1.4](./MES-Varistor-Guide-FA%20v1_4.pdf)
- 🖼️ [浏览教学图片与信息图](./Images/README.md)
- 🎨 [浏览 MES 图形资源](./Images/GitHub-Assets/README.md)

## 压敏电阻选型的四项关键参数

| 参数 | 含义与选型要点 |
|---|---|
| **MCOV — 最大连续工作电压** | 应高于电路可能出现的最高正常工作电压，并考虑电源公差及工作条件。 |
| **箝位电压（V₍C₎）** | 浪涌电流流过 MOV 时器件两端的残余电压，必须与被保护设备的耐压能力相匹配。 |
| **峰值浪涌电流（Iₚₑₐₖ）** | 应高于预期浪涌电流，并符合相应测试波形的条件。 |
| **能量额定值（J）** | 应满足预期瞬态能量、波形及重复次数的要求。 |

此外，还应检查规定测试电流下的压敏电压（例如 V₁mA）、电容、圆片尺寸、环境温度、绝缘间距，以及与保险丝或热脱扣装置的配合。

## 设计与安全注意事项

- 压敏电阻通常**并联在受保护的输入端或负载两端**。
- 箝位电压并非与电流无关的固定值，而是取决于浪涌电流和波形。
- 对于连接市电的设备，必须考虑 MOV 与保险丝或热脱扣装置之间的配合。MOV 过应力后可能发生短路并产生过热。
- 应依据制造商提供的准确数据手册和完整型号选择器件。不同测试波形或条件下的额定值不可直接比较。
- 对于雷击及高能量瞬态环境，可能需要采用 MOV、TVS 和 GDT 协调配合的多级保护方案。
- 教学示例不能替代产品安全评估、适用标准审查及最终器件数据手册验证。

## 教学图片与示意图

以下预览展示了部分波斯语教学信息图。点击图片可查看原始高清文件。

<p align="center">
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-00.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-00.jpg" width="30%" alt="压敏电阻简介"></a>
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-01.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-01.jpg" width="30%" alt="MOV 结构与工作原理"></a>
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-02.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-02.jpg" width="30%" alt="数据手册参数"></a>
</p>
<p align="center">
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-03.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-03.jpg" width="30%" alt="工作电压与箝位电压"></a>
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-04.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-04.jpg" width="30%" alt="浪涌电流与能量"></a>
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-05.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-05.jpg" width="30%" alt="压敏电阻尺寸"></a>
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES 分隔图">
</p>

## 在 MES 技术资料库中的位置

本指南位于 **Application Notes → Varistor / VDR** 分类下。更多工程技术资料请访问 [MES Technical Library](../../README.md)。

## 编制与发布

**معمار الکترونیک صنعت**  
**MEMAR ELECTRONIC SANAT (MES)**

与您携手设计和制造可靠的电子电路

- Telegram: [Memar Electronic](https://t.me/Memar_Electronic)
- Instagram: [Memar Electronic](https://www.instagram.com/Memar.Electronic)
- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)
- Email: [Memari.h@gmail.com](mailto:Memari.h@gmail.com)

<p align="center">
  <img src="Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="140" alt="MES 动态标志">
</p>
