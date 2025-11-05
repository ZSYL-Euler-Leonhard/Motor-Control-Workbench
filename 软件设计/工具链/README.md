# 电机控制开发工具链

## 概述

本目录包含电机控制系统开发所需的工具链配置文件、项目模板和辅助脚本。合理配置和使用这些工具可以显著提高开发效率和代码质量。

## 工具链组成

### 1. 开发环境

- **STM32CubeIDE** - 官方推荐的集成开发环境
- **Keil MDK-ARM** - 商业IDE，功能完善
- **STM32CubeMX** - 配置生成工具
- **STM32 Motor Control Workbench** - 电机控制专用配置工具

### 2. 调试工具

- **ST-Link/V2** - 调试器和编程器
- **ST-Link Utility** - ST-Link配置和固件更新工具
- **STM32CubeMonitor** - 实时变量监控工具

### 3. 分析工具

- **ST Motor Profiler** - 电机参数辨识和性能分析工具
- **MATLAB/Simulink** - 算法仿真和分析（可选）
- **Serial Studio** - 串口数据可视化工具（开源）

### 4. 版本控制

- **Git** - 代码版本控制系统
- **GitHub/Gitee** - 代码托管平台

## 工具安装与配置

### 1. STM32CubeIDE 安装

**下载地址**：[STM32CubeIDE官方下载](https://www.st.com/en/development-tools/stm32cubeide.html)

**安装步骤**：
1. 下载适合您操作系统的安装包
2. 运行安装程序，按照向导完成安装
3. 启动IDE，完成初始配置（如工作空间设置）

**推荐版本**：STM32CubeIDE 1.12.0+

### 2. Motor Control Workbench 安装

**下载地址**：[ST Motor Control Workbench官方下载](https://www.st.com/en/development-tools/stm32-motor-control-workbench.html)

**安装步骤**：
1. 下载最新版本的安装包
2. 运行安装程序，按照向导完成安装
3. 安装完成后，可从开始菜单启动

**推荐版本**：STM32 Motor Control Workbench 5.4.0+

### 3. ST-Link驱动安装

**下载地址**：[ST-Link驱动官方下载](https://www.st.com/en/development-tools/st-link-v2.html)

**安装步骤**：
1. 下载驱动安装包
2. 运行安装程序，按照向导完成安装
3. 连接ST-Link调试器，确认驱动安装成功

## Motor Control Workbench 配置

### 1. 项目创建

```
1. 启动STM32 Motor Control Workbench
2. 点击 "New Project"
3. 选择目标MCU系列和型号（如STM32G431CBT6）
4. 选择电机类型（PMSM或BLDC）
5. 配置项目名称和保存路径
6. 点击 "Create"
```

### 2. 电机参数配置

**基本参数**：
- 电机类型：PMSM（永磁同步电机）或BLDC（无刷直流电机）
- 极对数：根据电机规格设置
- 额定电压：电机额定工作电压
- 额定电流：电机额定工作电流
- 额定速度：电机额定转速

**高级参数**：
- 定子电阻（Rs）：通常在0.1-1Ω之间
- d轴电感（Ld）：通常在0.1-10mH之间
- q轴电感（Lq）：对于表贴式电机，与Ld近似相等
- 反电动势常数：通常在0.1-1V/(rad/s)之间

### 3. 控制模式配置

**FOC控制模式**：
- Id=0控制：最常用的控制策略
- 最大转矩电流比（MTPA）控制：高效率控制策略
- 弱磁控制：高速运行时使用

**PWM配置**：
- PWM模式：中心对齐或边沿对齐
- PWM频率：10kHz-20kHz（推荐）
- 死区时间：1-5μs（根据MOSFET特性调整）

**电流采样配置**：
- 采样方式：单电阻、双电阻或三电阻
- ADC分辨率：12-16位
- 采样频率：20kHz-40kHz

### 4. 传感器配置

**编码器配置**：
- 编码器类型：增量式编码器
- 线数：如500线、1000线等
- 计数模式：4倍频或2倍频
- 方向：顺时针或逆时针

**霍尔传感器配置**：
- 霍尔信号数量：3个
- 信号顺序：ABC或ACB等
- 滤波参数：根据噪声情况调整

**无传感器配置**：
- 观测器类型：滑模观测器、模型参考自适应观测器等
- 启动策略：I-f启动或电流斜坡启动
- 参数设置：根据电机特性调整

### 5. 代码生成

```
1. 完成所有配置后，点击 "Generate Code"
2. 选择生成代码的目标IDE（STM32CubeIDE或Keil MDK）
3. 选择输出路径
4. 点击 "Generate"
5. 生成完成后，可在指定路径找到项目文件
```

## STM32CubeIDE 项目配置

### 1. 导入项目

```
1. 启动STM32CubeIDE
2. 选择 "File" > "Import"
3. 选择 "Existing Projects into Workspace"
4. 浏览到Motor Control Workbench生成的项目文件夹
5. 选择项目，点击 "Finish"
```

### 2. 项目属性配置

**C/C++ Build Settings**：
- **优化级别**：推荐使用 "Optimize for size (-Os)" 或 "Optimize for speed (-O2)"
- **调试信息**：添加 "Generate debug info (-g)"
- **警告级别**：推荐使用 "All warnings (-Wall)"

**MCU Settings**：
- 确认目标MCU型号正确
- 确认时钟配置正确

### 3. 调试配置

```
1. 点击 "Run" > "Debug Configurations"
2. 选择 "STM32 Cortex-M C/C++ Application"
3. 点击 "New Configuration"
4. 在 "Main" 选项卡中，选择正确的项目和可执行文件
5. 在 "Debugger" 选项卡中，选择 "ST-Link (ST-LINK GDB server)"
6. 配置接口为 "SWD"
7. 设置 "Reset Behavior" 为 "Software System Reset"
8. 点击 "Apply" 保存配置
```

## 编译与调试流程

### 1. 编译项目

```
1. 确保项目无语法错误
2. 点击工具栏中的 "Build" 按钮（锤子图标）
3. 或使用快捷键 Ctrl+B
4. 编译成功后，可在 "Console" 窗口看到编译结果
```

### 2. 下载与调试

```
1. 连接ST-Link调试器到目标板
2. 点击工具栏中的 "Debug" 按钮（虫子图标）
3. 或使用快捷键 F11
4. IDE会下载程序并进入调试模式
5. 可以设置断点、单步执行、查看变量等
```

### 3. 烧录程序

```
1. 点击 "Run" > "Run Configurations"
2. 选择之前创建的调试配置
3. 点击 "Run" 按钮（绿色箭头）
4. 或使用快捷键 Ctrl+F11
5. IDE会下载程序并运行，但不会进入调试模式
```

## 项目模板

### 1. 基础模板

提供最小功能的电机控制项目模板，包含：
- 基本系统初始化
- 简单的FOC算法实现
- 基本的PWM和ADC配置

### 2. 高级模板

提供完整功能的电机控制项目模板，包含：
- 完整的FOC算法实现
- 多模式控制（位置、速度、电流）
- 完善的保护机制
- 通信接口（UART、CAN）
- 故障诊断功能

## 辅助脚本

### 1. 编译脚本

用于自动化编译过程的脚本，支持命令行编译。

### 2. 调试脚本

用于自动化调试过程的脚本，支持快速配置调试环境。

### 3. 固件升级脚本

用于通过串口或其他接口升级固件的脚本。

## 开发流程建议

### 1. 阶段式开发

1. **硬件验证阶段**：
   - 验证电源、时钟、IO功能
   - 验证PWM输出和ADC采样
   - 验证基本通信功能

2. **算法实现阶段**：
   - 实现基本的FOC算法
   - 配置PID控制器
   - 实现电流环控制

3. **功能完善阶段**：
   - 添加速度环和位置环控制
   - 实现保护功能
   - 添加通信和诊断功能

4. **优化测试阶段**：
   - 优化控制参数
   - 测试各种工作条件下的性能
   - 进行长期稳定性测试

### 2. 版本控制规范

**分支管理**：
- `main`：稳定版本分支
- `develop`：开发主分支
- `feature/xxx`：新功能分支
- `bugfix/xxx`：bug修复分支
- `release/vx.y.z`：发布分支

**提交规范**：
- 提交信息格式：`[类型]: 简短描述`
- 类型包括：feat（新功能）、fix（bug修复）、docs（文档）、style（代码风格）、refactor（重构）、test（测试）、chore（构建/工具）

## 常见问题解决

### 1. Motor Control Workbench 问题

- **问题**：无法识别目标MCU
  **解决方法**：更新到最新版本的Motor Control Workbench

- **问题**：生成的代码编译出错
  **解决方法**：检查配置参数是否正确，特别是时钟配置

### 2. 编译问题

- **问题**：编译提示找不到头文件
  **解决方法**：检查包含路径配置，确保路径正确

- **问题**：链接错误
  **解决方法**：检查是否缺少源文件或库文件

### 3. 调试问题

- **问题**：无法连接目标板
  **解决方法**：检查ST-Link连接、驱动安装、目标板电源

- **问题**：调试时程序无法运行
  **解决方法**：检查复位配置，尝试使用硬件复位

## 性能优化建议

### 1. 编译器优化

- 使用 `-O2` 优化级别提高性能
- 关键函数使用 `__attribute__((optimize("O3")))` 标记
- 内联关键函数减少函数调用开销

### 2. 代码优化

- 使用CORDIC加速器优化三角函数计算
- 使用定点数替代浮点数（对于资源受限平台）
- 优化中断处理函数，减少执行时间

### 3. 调试技巧

- 使用STM32CubeMonitor实时监控变量
- 使用逻辑分析仪分析PWM和编码器信号
- 使用示波器分析电流和电压波形

## 参考资源

- [STM32CubeIDE用户手册](https://www.st.com/resource/en/user_manual/dm00452640-stm32cubeide-user-guide-stmicroelectronics.pdf)
- [STM32 Motor Control Workbench使用指南](https://www.st.com/resource/en/user_manual/dm00323602-stm32-motor-control-workbench-mc-workbench-user-manual-stmicroelectronics.pdf)
- [ST电机控制库文档](https://www.st.com/resource/en/user_manual/dm00355723-stm32-motor-control-sdk-stmicroelectronics.pdf)
- [STM32G4系列参考手册](https://www.st.com/resource/en/reference_manual/dm00370193-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)