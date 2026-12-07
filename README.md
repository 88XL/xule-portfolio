# 许乐 · 作品集

电子信息科学与技术本科在读，方向：嵌入式开发 / 嵌入式视觉 / ROS2 无人车。
本仓库用于存放项目演示视频与说明文档，方便直接在线查看。

## 演示视频

| 项目 | 内容 | 观看 |
| --- | --- | --- |
| ROS2 无人车雷达避障 | ROS2 + 雷达/IMU 数据采集、Cartographer 2D SLAM 建图、Nav2 导航与锥桶避障联调 | [在线播放](https://cdn.jsdelivr.net/gh/88XL/xule-portfolio@main/Ros2.mp4) · [下载](https://github.com/88XL/xule-portfolio/raw/main/Ros2.mp4) |
| 呆萌侠平衡车（光电组） | STC32G12K128 电机驱动、灰度传感器 ADC 采样、ICM42688 陀螺仪数据联调 | [在线播放](https://cdn.jsdelivr.net/gh/88XL/xule-portfolio@main/DaiMX.mp4) · [下载](https://github.com/88XL/xule-portfolio/raw/main/DaiMX.mp4) |

> 视频建议点「在线播放」，浏览器可直接观看；若加载慢可点「下载」。

## 作品照片

<p align="center">
  <img src="images/embedded-control-board.jpg" width="48%" alt="智能垃圾桶实物">
  <img src="images/quiz-buzzer.jpg" width="48%" alt="八路抢答器实物">
</p>
<p align="center">
  <sub>智能垃圾桶 · TCRT5000 红外检测 / 光敏 / SG90 舵机　　|　　八路抢答器 · 51 单片机 / 数码管 / 蜂鸣器</sub>
</p>

<p align="center">
  <img src="images/audio-led-device.jpg" width="36%" alt="音乐频谱灯实物">
  <br>
  <sub>音乐频谱灯 · 音频输入 / LED 驱动</sub>
</p>

## 文档

| 文件 | 说明 |
| --- | --- |
| [Work.docx](https://github.com/88XL/xule-portfolio/raw/main/Work.docx) | 项目说明文档（图片版），点击下载后用 Word 查看 |

> GitHub 不支持在线预览 .docx，需下载后打开。

## 项目要点

- **ROS2 无人车**：`/scan` 雷达与 `/IMU_data` 数据采集与异常排查，`ros2 topic echo/hz` 校验数据与频率，`tf2_echo` 校验 map→base_footprint 坐标变换；Cartographer 融合建图；Nav2 参数调优与 0.9m 窄通道避障。
- **嵌入式硬件**：51 单片机（STC89C52 / STC15F2K60S2 / STC32G12K128）开发，Keil + STC-ISP，外设含 EEPROM、DS18B20、DS1302、PCF8591、ULN2003 等。
- **硬件设计**：嘉立创 EDA 原理图与双层 PCB，热风枪焊接 QFN/DFN/QFP，示波器与万用表调试。

## 联系方式
- 求职方向：汽车电子 / 新能源汽车 · 边缘 AI / 嵌入式视觉
