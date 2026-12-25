---
layout: page
title: "Projects 项目"
permalink: projects
---

# Projects 项目

* [3D 打印机固件更新 / 3D Printer USB Bootloader](https://github.com/YanMinge/udisk_bootloader): 让基于 LPC1768 的 3D 打印机从 U 盘读取并更新固件，写入后用 CRC32 校验。<br/>
  <span lang="en">A bootloader for LPC1768-based 3D printers that installs firmware from a USB drive and verifies it with CRC32 after writing.</span>
* [AirBoxnano](https://github.com/danfei/AirBoxnano): 使用 PMS5003S 传感器检测空气中的 PM2.5 和甲醛。<br/>
  <span lang="en">An air quality monitor that uses a PMS5003S sensor to measure PM2.5 and formaldehyde levels.</span>
* [AMCC · Anders Ma Copter Control](https://github.com/andersma/amcc): 读取飞行器传感器数据，用三维飞机模型实时显示传感器板的姿态。<br/>
  <span lang="en">A tool that reads aircraft sensor data and displays the sensor board’s orientation in real time using a 3D aircraft model.</span>
* [AntiKeyRepetition](https://gitlab.soraharu.com/XiaoXi/AntiKeyRepetition.h) ([GitHub](https://github.com/yanranxiaoxi/AntiKeyRepetition.h)): 一个 Arduino 按键库，无需调用 `delay()` 就能避免按键重复触发。<br/>
  <span lang="en">An Arduino library that prevents repeated button triggers without using `delay()`.</span>
* [Arduino 舵机门锁 / Arduino Servo Door Lock](https://gitlab.soraharu.com/XiaoXi/Arduino-based-Multi-way-Door-Lock): 用舵机驱动的门锁原型，可通过 RFID 卡、红外遥控器或 433 MHz 遥控器控制。<br/>
  <span lang="en">An Arduino door lock prototype driven by a servo and controlled by RFID cards, infrared remotes or 433 MHz remotes.</span>
* [ARTEC AM21](https://github.com/danfei/artec-am21): 让 ARTEC AM21 串口鼠标在 Windows 95 下工作的工具，附 DOS 和 Linux 诊断程序。<br/>
  <span lang="en">A utility for using the ARTEC AM21 serial mouse with Windows 95, with diagnostic tools for DOS and Linux.</span>
* [Artanis](https://www.gnu.org/software/artanis/): 用 Scheme 编写的高性能单体式 Web 框架。<br/>
  <span lang="en">A fast, monolithic web framework written in Scheme.</span>
* 自动煮蛋器 / Automatic Egg Cooker: 在沸水和较凉的水之间交替转移鸡蛋，自动完成周期性烹饪。<br/>
  <span lang="en">A device that cooks eggs by automatically moving them between boiling and cooler water.</span>
* [模拟软盘 / CH331A Floppy Emulator](https://github.com/yanranxiaoxi/Floppy-based-on-CH331A): 用 CH331A 和一颗 EEPROM 模拟软盘，容量为 32 KiB，板上带有写保护开关。另有一款把模拟软盘和[三口 USB 2.0 集线器](https://gitlab.soraharu.com/XiaoXi/Floppy-and-3-USB-2.0-Hub)做在同一块板上的设计。<br/>
  <span lang="en">A 32 KiB floppy disk emulator built around a CH331A and an EEPROM, with a physical write-protect switch. A [variant](https://github.com/yanranxiaoxi/Floppy-and-3-USB-2.0-Hub) combines the floppy emulator and a three-port USB 2.0 hub on one board.</span>
* [捡球机器人 / Ball-Picking Robot](https://github.com/YanMinge/Raspi_Opencv_Picking_Robot): 树莓派用 OpenCV 按颜色找球，Makeblock Orion 控制机器人转向、靠近，再把球捡起来。<br/>
  <span lang="en">A Raspberry Pi uses OpenCV to locate a ball by color. A Makeblock Orion board steers the robot toward it and controls the pickup mechanism.</span>
* [Bike2Go](https://github.com/hutualive/bike2go-app): 共享单车原型的微信小程序客户端。<br/>
  <span lang="en">A WeChat Mini Program for a bike-sharing prototype.</span>
* [博大精深 / Chinese HTML](https://gitlab.soraharu.com/XiaoXi/Chinese-HTML): 用中文标签和样式编写网页，再由 JavaScript 转换成浏览器能显示的 HTML。<br/>
  <span lang="en">A JavaScript interpreter that turns Chinese tags and style declarations into a web page.</span>
* [claude-env-cleanup](https://github.com/pnedfff/claude-env-cleanup): 检查 macOS 上 Claude、CC Switch 等工具遗留文件的 Codex 技能。默认只读，经确认后可清理缓存和日志。<br/>
  <span lang="en">A Codex skill that checks for files left behind by Claude, CC Switch and related tools on macOS. It runs in read-only mode by default and can remove caches and logs with your approval.</span>
* [Codey 实物编程 / Physical Programming for Codey](https://github.com/YanMinge/Physical_Programming_For_Codey): 把实体积木排成程序。树莓派通过摄像头识别积木的排列，生成 Python 代码并传给 Codey 运行。<br/>
  <span lang="en">Arrange physical blocks to write a program. A Raspberry Pi reads the layout with a camera, generates Python code and sends it to Codey to run.</span>
* [织码 / CoreWeave](https://github.com/danfei/CoreWeave): 受磁芯绳存储器启发，用穿线卡片输入字符和指令，由 RP2040 读取并显示计算过程。<br/>
  <span lang="en">A hands-on computer inspired by core-rope memory. An RP2040 reads characters and instructions from wired cards and displays the computation.</span>
* [Custom-48](https://github.com/danfei/custom-48-keyboard): 一把带五向摇杆的 48 键机械键盘，摇杆可控制鼠标指针。<br/>
  <span lang="en">A 48-key mechanical keyboard with a five-way joystick for controlling the mouse pointer.</span>
* [赛博魔方 / Cyber Magic Cube](https://github.com/lz614/syber-magic-cube): 鸟哥用六块 64×64 全彩 LED 点阵屏做成的电子魔方，可用蓝牙遥控器操作，支持二阶、三阶魔方模式和字幕显示。曾在 2026 年深圳 Maker Faire 展出。<br/>
  <span lang="en">Built by 鸟哥 (lz614) with six 64×64 RGB LED panels, this electronic puzzle cube supports 2×2 and 3×3 modes, text display and Bluetooth remote control. Exhibited at Maker Faire Shenzhen 2026.</span>
* [桌面不间断电源 / Desktop UPS](https://github.com/yanranxiaoxi/Portable-Desktop-Uninterruptible-Power-Supply): 为树莓派等低功耗设备设计的便携式不间断电源。<br/>
  <span lang="en">A portable uninterruptible power supply for low-power devices such as the Raspberry Pi.</span>
* [DIYduino](https://github.com/szdiy/DIYduino): 供初学者练习焊接的电路板，采用直插式元件。<br/>
  <span lang="en">A board with through-hole components, including DIP packages, for beginners to practise soldering.</span>
* [dun](https://github.com/szdiy/dun): 探索远程读取社区空间的机械水表，记录每日用水量。<br/>
  <span lang="en">An experiment in reading the hackerspace’s mechanical water meter remotely and logging daily water use.</span>
* [duo](https://sites.google.com/site/atommann2/szdiy-projects/project-duo?authuser=0): 智能仪表。<br/>
  <span lang="en">A smart meter.</span>
* [DustSensorShield](https://github.com/danfei/DustSensorShield): 使用夏普 GP2Y10 粉尘传感器的 Arduino 扩展板。<br/>
  <span lang="en">An Arduino shield with a Sharp GP2Y10 dust sensor.</span>
* [Edmund(IRCBot)](https://groups.google.com/g/szdiy/c/xQJAhS14c5I): 曾在 #szdiy 频道运行的 IRC 机器人。<br/>
  <span lang="en">An IRC bot that ran in the #szdiy channel.</span>
* [eliug](https://github.com/szdiy/eliug): 用 GNU Guile Scheme 编写的智能 IRC 机器人。<br/>
  <span lang="en">An intelligent IRC bot written in GNU Guile Scheme.</span>
* [FacePhone](https://groups.google.com/g/szdiy/c/U5vj32C4Vw0/): 按下照片按键即可拨号的电话。<br/>
  <span lang="en">A phone that lets you dial by pressing a photo button.</span>
* [Game of Life](https://sites.google.com/site/atommann2/szdiy-projects/game-of-life?authuser=0): 在深圳大学的一次黑客马拉松上制作的生命游戏。<br/>
  <span lang="en">A Game of Life project created at a hackathon at Shenzhen University.</span>
* [环宇寻声 / GlobeSound](https://github.com/iamsk/globesound): 转动实体地球仪，让想听的地区朝上，就能收听当地电台。<br/>
  <span lang="en">Turn a globe to listen to radio stations from the region facing up.</span>
* [HAX Pong](https://github.com/atommann/haxpong): 把 HAX 标志做成一块可以玩 Pong 的电路板。<br/>
  <span lang="en">A circuit board shaped like the HAX logo that plays Pong.</span>
* 自酿啤酒与发酵箱温度监测 / Homebrewing & Fermentation Temperature Monitoring: 在柴火自酿啤酒，记录并绘制发酵箱冰块一侧的温度变化。<br/>
  <span lang="en">Homebrewing at Chaihuo, with temperature readings logged and plotted on the ice side of the fermentation chamber.</span>
* [LabZero iBeacon](https://github.com/yangchengwork/labzero_diy): 在微信小程序中试用 iBeacon 蓝牙信标的实验项目。<br/>
  <span lang="en">An experiment with iBeacon Bluetooth beacons in a WeChat Mini Program.</span>
* [InkPanel](https://github.com/lessonwill/inkpanel): 把 Kindle Paperwhite 3 改成墨水屏看板，显示天气、日历和 NAS 状态。<br/>
  <span lang="en">A Kindle Paperwhite 3 repurposed as an e-ink dashboard for weather, calendar events and NAS status.</span>
* [InteractiveHtmlBom 中文版](https://gitlab.soraharu.com/XiaoXi/InteractiveHtmlBom) ([GitHub](https://github.com/yanranxiaoxi/InteractiveHtmlBom)): 从嘉立创 EDA 导出的 PCB 文件生成交互式物料清单，方便焊接时查找元件位置。<br/>
  <span lang="en">A Chinese edition of Interactive HTML BOM that generates an interactive parts list from EasyEDA board files to help locate components during assembly.</span>
* [LiveSub BLE · SZDIY Edition](https://github.com/danfei/livesub-ble-led): 在 Android 手机上离线进行中英双向语音翻译，通过低功耗蓝牙将字幕发送到 LED 点阵屏。<br/>
  <span lang="en">An Android app that translates speech between Chinese and English offline and sends subtitles to an LED matrix over Bluetooth Low Energy.</span>
* [磁悬浮 / Maglev](https://github.com/charles-lyc/maglev): 自制磁悬浮装置，通过速度反馈抑制振荡。<br/>
  <span lang="en">A DIY magnetic levitation system that uses velocity feedback to damp oscillations.</span>
* Makeblock 串口工具 / Makeblock Serial Tools ([Firefly](https://github.com/YanMinge/firefly_upload) · [Neuron](https://github.com/YanMinge/neuron_firmware_upgrade)): 两款 Python 串口工具，分别用于向 Makeblock 设备上传文件和更新指定 Neuron 模块的固件。<br/>
  <span lang="en">Two Python serial tools for uploading files to Makeblock devices and updating the firmware of a selected Neuron module.</span>
* [Mi Pad 2 RTSP Monitor](https://github.com/danfei/mipad2-rtsp-monitor): 将旧款小米平板 2 改造成开机即全屏播放 RTSP 视频流的监视器。<br/>
  <span lang="en">A Xiaomi Mi Pad 2 repurposed as a monitor that displays an RTSP video stream full-screen on startup.</span>
* [MM32 红外收发 / MM32 Infrared Transceiver](https://github.com/YanMinge/mm32_irmp_irsnd): 在 MM32 单片机上解码红外遥控信号，显示协议、地址和指令，也可按键发送红外信号。<br/>
  <span lang="en">An MM32 microcontroller decodes infrared remote signals, reports the protocol, address and command, and transmits infrared signals at the press of a button.</span>
* [MM32 电源管理板固件 / MM32 Power Hub Firmware](https://github.com/YanMinge/mm32_power_hub): 用 MM32 单片机监测电池电压和 USB 连接状态，处理按键开关机。<br/>
  <span lang="en">Firmware for an MM32 microcontroller that monitors battery voltage and USB connection status and handles power button presses.</span>
* [摩尔斯码温度计 / Morse Code Thermometer](https://github.com/atommann/temp2morse-led): 只用一颗 LED，以摩尔斯码闪出温度读数。<br/>
  <span lang="en">A thermometer that flashes the temperature in Morse code using a single LED.</span>
* MotoDrive 双路电机驱动板 / MotoDrive: 可分别控制两台直流电机的驱动板，有 [L298N](https://gitlab.soraharu.com/XiaoXi/MotoDrive-L298N-Solution) 和 [MX1508](https://gitlab.soraharu.com/XiaoXi/MotoDrive-MX1508-Solution) 两种设计。<br/>
  <span lang="en">A dual-channel board for controlling two DC motors independently, with designs based on the [L298N](https://github.com/yanranxiaoxi/MotoDrive-L298N-Solution) and [MX1508](https://github.com/yanranxiaoxi/MotoDrive-MX1508-Solution).</span>
* [双管 Wi-Fi 盖革计数器 / MWGC-2T](https://gitlab.soraharu.com/XiaoXi/Multi-adaptation-Wi-Fi-Geiger-Counter-Double-Tube-Type) ([GitHub](https://github.com/yanranxiaoxi/Multi-adaptation-Wi-Fi-Geiger-Counter-Double-Tube-Type)): 基于 ESP8266 的盖革计数器，带触摸屏，可安装两支计数管，支持多种管型。<br/>
  <span lang="en">An ESP8266-based Geiger counter with a touchscreen and slots for two tubes. It accommodates several tube types.</span>
* [Orange Maze](https://github.com/szdiy/orange-maze): 用 Makeblock 套件搭建的平衡迷宫游戏。<br/>
  <span lang="en">A balancing maze game built with Makeblock kits.</span>
* [PCB Assembly Map](https://github.com/Davidzw211/pcb-assembly-map): 用物料清单和贴片坐标生成离线交互式物料表及双面 PCB 位号图。点选元件可查规格，也可从物料表反查板上位置。<br/>
  <span lang="en">Generates an offline interactive BOM and printable assembly drawings for both sides of a PCB. Select a part on the board to see its specifications, or find it on the board from the parts list.</span>
* 绘图机器人 / Pen Plotter: 成员共同筹集零件并组装的绘图机器人。<br/>
  <span lang="en">A pen plotter built by members who pooled resources to buy the parts.</span>
* [拼搭 / Pindar](https://github.com/charles-lyc/pindar): 将电源板、处理器板和功能板叠在一起，快速搭建电子原型。<br/>
  <span lang="en">A modular electronics kit with stackable power, processor and peripheral boards for rapid prototyping.</span>
* [PiTrans](https://github.com/charles-lyc/pi_trans): 用树莓派实时生成中英双语字幕，同一局域网内的听众可用手机查看。<br/>
  <span lang="en">A Raspberry Pi generates live Chinese and English captions that people on the same network can read on their phones.</span>
* [PixelBridge](https://github.com/danfei/PixelBridge): 基于 ESP32-S3 的 64 × 64 LED 点阵时钟，可自动调节亮度、显示生日提醒和串口消息。<br/>
  <span lang="en">An ESP32-S3 clock with a 64 × 64 LED matrix, automatic brightness adjustment, birthday reminders and messages over serial ports.</span>
* [POLASCII](https://github.com/szdiy/polascii): 能打印照片二维码的 ASCII 相机。<br/>
  <span lang="en">An ASCII camera that prints a QR code for each image.</span>
* [脉搏打印机 / Pulse Printer](https://github.com/szdiy/pulse_printer): 手指按住传感器约十秒，热敏打印机会打印一张脉搏波形图。曾在 2024 年 Maker Faire 展出。<br/>
  <span lang="en">Hold a finger on the sensor for about ten seconds to get a thermal printout of your pulse waveform. Exhibited at Maker Faire 2024.</span>
* [Punched Tape Printer](https://groups.google.com/g/szdiy/c/e9RQLofUMH0): 用树莓派控制的穿孔纸带打印机，曾在 2023 年 Maker Faire 展出。<br/>
  <span lang="en">A Raspberry Pi–controlled paper tape punch exhibited at Maker Faire 2023.</span>
* [Punched Tape Reader](https://github.com/szdiy/punch-tape-reader): 穿孔纸带读取器，曾在 2024 年 Maker Faire 展出。<br/>
  <span lang="en">A punched tape reader exhibited at Maker Faire 2024.</span>
* [树莓派交通灯识别 / Raspberry Pi Traffic Light Detector](https://github.com/YanMinge/raspi_traffic-light-detector): 用 OpenCV 从摄像头画面中识别红、黄、绿灯，通过串口发送识别结果。<br/>
  <span lang="en">Uses OpenCV to detect red, yellow and green traffic lights in a live camera feed and sends the result over a serial port.</span>
* [RealSense Camera for ROS](https://github.com/BlazingForests/realsense_camera): 在 ROS 中读取 Intel RealSense 相机的彩色图像和深度图，生成三维点云。配套的 [Windows 工具](https://github.com/BlazingForests/realsense_camera_tools)可生成图像对齐所需的映射表。<br/>
  <span lang="en">A ROS package that captures color and depth images from Intel RealSense cameras and generates 3D point clouds. The companion Windows tools generate lookup tables to align the images.</span>
* [Repofy](https://gitlab.soraharu.com/XiaoXi/repofy): 把 GitHub Releases 中的安装包整理成 APT 和 RPM 软件仓库，方便 Linux 用户安装和更新。<br/>
  <span lang="en">A self-hosted service that turns packages from GitHub Releases into APT and RPM repositories for Linux users.</span>
* [Retro 1999](https://groups.google.com/g/szdiy/c/e9RQLofUMH0): 用 ThinkPad、Windows 98 和拨号网络重现 1999 年的上网体验。<br/>
  <span lang="en">A recreation of dial-up internet access in 1999 using a ThinkPad running Windows 98.</span>
* [智能舵机 / Smart Servo](https://github.com/YanMinge/Smart_servo): 智能舵机固件，配有磁编码器模块、一拖四转接板的程序和机械臂测试工具。<br/>
  <span lang="en">Smart servo firmware with code for a magnetic encoder module and a four-port adapter board, plus a tool for testing a robotic arm.</span>
* [贴片电阻标签 / SMD Resistor Labels](https://github.com/atommann/smd_ptouch): 在 Linux 下按阻值批量生成标签，用兄弟 PT-1230PC 打印，方便整理贴片电阻样品册。<br/>
  <span lang="en">A Linux tool that generates and prints resistor value labels in batches on a Brother PT-1230PC for organizing SMD resistor sample books.</span>
* [STM32 Mega Mini](https://gitlab.soraharu.com/XiaoXi/STM32-Mega-Mini-based-on-STM32F10xCxTx) ([GitHub](https://github.com/yanranxiaoxi/STM32-Mega-Mini-based-on-STM32F10xCxTx)): 一款紧凑的 STM32 开发板，已在多款 STM32F103 芯片上测试。<br/>
  <span lang="en">A compact development board tested with several STM32F103 microcontrollers.</span>
* [SZDIY Party Online Minetest](https://groups.google.com/g/szdiy/c/ruDcrQbFxks): SZDIY 在 Minetest 中举办的线上聚会。<br/>
  <span lang="en">An online SZDIY gathering in Minetest.</span>
* [szdiy7thduino](https://sites.google.com/site/atommann2/szdiy-projects/szdiy7thduino?authuser=0): SZDIY 七周年纪念电路板。<br/>
  <span lang="en">A circuit board marking SZDIY’s seventh anniversary.</span>
* [szdiyCam](https://github.com/szdiy/szdiyCam): 安装在 SZDIY 创客空间的树莓派相机。<br/>
  <span lang="en">A Raspberry Pi camera installed at the SZDIY Hackerspace.</span>
* [The Ultimate Hacking Matrix](https://groups.google.com/g/szdiy/c/Dh-xHqzdOTE): 自制键盘。<br/>
  <span lang="en">A DIY keyboard.</span>
* [TODO](https://groups.google.com/g/szdiy/c/VhhY53n2LFQ): 终端风格的待办事项工具。<br/>
  <span lang="en">A terminal-style to-do list.</span>
* Uno 系列开发板 / Uno Development Boards: 采用 Uno 板型的三款开发板，分别使用 [STC8](https://gitlab.soraharu.com/XiaoXi/8051-Uno-Development-Board-based-on-STC8G-and-STC8H)、[AVR](https://gitlab.soraharu.com/XiaoXi/Arduino-Uno-Development-Board-based-on-LGT8Fx8P-and-ATMEGAx8PB) 兼容芯片和 [STM32F0](https://gitlab.soraharu.com/XiaoXi/STM32-Uno-based-on-STM32F0xxKxTx) 系列单片机。<br/>
  <span lang="en">Three Uno-format development boards built around [STC8](https://github.com/yanranxiaoxi/8051-Uno-Development-Board-based-on-STC8G-and-STC8H), [AVR](https://github.com/yanranxiaoxi/Arduino-Uno-Development-Board-based-on-LGT8Fx8P-and-ATMEGAx8PB)-compatible and [STM32F0](https://github.com/yanranxiaoxi/STM32-Uno-based-on-STM32F0xxKxTx) microcontrollers.</span>
* [USBcablecracker](https://github.com/szdiy/USBcablecracker): 测量 USB 线缆电阻的设备。<br/>
  <span lang="en">A device for measuring the resistance of USB cables.</span>
* USBtiny 红外接收器 / USBtiny IR Receiver: 用电视遥控器在 Ubuntu 上控制鼠标指针的 USB 红外接收器原型。<br/>
  <span lang="en">A USB infrared receiver prototype for moving the mouse pointer in Ubuntu with a TV remote.</span>
* [离线语音小球灯 / Voice-Controlled Ball Light](https://gitlab.soraharu.com/XiaoXi/Offline-Voice-Control-Smart-Ball-Light) ([GitHub](https://github.com/yanranxiaoxi/Offline-Voice-Control-Smart-Ball-Light)): 给藤编小球灯装上离线语音模块，用语音控制 RGB 灯光。<br/>
  <span lang="en">A woven ball lamp fitted with a voice module that controls the RGB lighting without an internet connection.</span>
* [Voice MT](https://github.com/lessonwill/voice-mt): 在树莓派 5 上离线识别和翻译中英文语音，在终端实时显示原文和译文。<br/>
  <span lang="en">An offline interpreter for Raspberry Pi 5 that displays live Chinese and English transcripts and translations in a terminal.</span>
* [window-clock](https://github.com/szdiy/window-clock): 安装在窗户上的 LED 时钟。<br/>
  <span lang="en">LED clocks mounted on windows.</span>
* [xping](https://github.com/bopjiang/xping): 用 Go 编写的网络诊断工具，分别统计 DNS 解析和 TCP 连接耗时。<br/>
  <span lang="en">A network diagnostic tool written in Go that reports DNS lookup and TCP connection times separately.</span>

## Community Infrastructure 社区基础设施

社区成员维护着联邦宇宙节点 [szdiy.social](https://szdiy.social/)，也为大家众筹的 [3D 打印机](/printer)搭建了在线打印服务。
<br/><span lang="en">Members maintain our Fediverse instance, [szdiy.social](https://szdiy.social/), and set up an online printing service for the [3D printer](/printer) we funded together.</span>
