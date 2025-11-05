# 电机驱动软件设计

<div align="center">
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/项目状态-开发中-blue.svg" alt="项目状态" />
  </a>
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/STM32-支持-green.svg" alt="STM32支持" />
  </a>
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/FOC-算法-yellow.svg" alt="FOC算法" />
  </a>
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/无传感器-支持-green.svg" alt="无传感器支持" />
  </a>
</div>

## 📋 项目概述

本目录包含基于ST Motor Control Workbench开发的高性能电机驱动系统软件设计实现，专注于在STM32微控制器平台上实现高效、稳定的磁场定向控制（FOC）算法。软件架构采用严格的分层设计理念，充分利用STM32G4系列微控制器的先进特性（如CORDIC加速器、DSP指令集等），确保系统在保证控制精度的同时，满足实时性要求。

本设计适用于永磁同步电机（PMSM）和无刷直流电机（BLDC）的高性能控制应用场景，包括工业自动化、机器人、电动工具等领域。

## 📁 目录结构

```
├── 固件代码/      # 嵌入式控制程序
│   ├── 初始化/    # 系统时钟、外设配置代码
│   ├── 中断服务/  # 定时器中断、ADC中断等处理函数
│   ├── 驱动层/    # 外设驱动实现
│   ├── 用户应用/  # 用户自定义控制逻辑
│   └── 系统配置/  # 时钟、引脚、外设配置文件
├── 算法实现/      # FOC算法核心实现
│   ├── FOC核心/   # 坐标变换、SVM调制
│   ├── PID控制/   # 电流环、速度环、位置环
│   ├── 观测器/    # 无传感器位置观测器
│   └── 参数配置/  # 电机参数和控制器参数
├── 工具链/        # 开发工具配置
│   ├── MCWB配置/  # Motor Control Workbench项目文件
│   ├── 编译配置/  # Keil MDK或STM32CubeIDE项目
│   └── 调试脚本/  # 调试和测试脚本
└── README.md      # 本说明文档
```

## 🏗️ 软件架构

### 分层设计

软件采用严格的分层架构设计，确保模块之间的低耦合性和高内聚性，便于维护和扩展。各层职责明确，通过清晰的接口进行交互。

```
+---------------------------+
|         应用层            |  # 用户控制逻辑、通信处理、诊断功能
+---------------------------+
|         控制层            |  # 速度/位置控制、轨迹规划、保护机制
+---------------------------+
|         算法层            |  # FOC核心算法、坐标变换、SVM调制
+---------------------------+
|         中间层            |  # 外设抽象、数据处理、状态管理
+---------------------------+
|         驱动层            |  # HAL/LL库、寄存器直接访问、底层配置
+---------------------------+
|         硬件平台          |  # STM32微控制器及外设
+---------------------------+
```

### 代码层次架构

| 层次名称 | 主要职责 | 文件位置 | 关键特性 |
|---------|---------|---------|--------|
| 应用层 | 高级控制策略、用户交互、系统监控 | 固件代码/用户应用/ | 可定制性高、功能扩展 |
| 控制层 | 多环控制算法、保护机制、状态机 | 固件代码/控制/ | 实时性要求高、稳定性关键 |
| 算法层 | FOC核心算法实现、坐标变换 | 算法实现/ | 计算密集型、精度要求高 |
| 中间层 | 数据处理、事件调度、资源管理 | 固件代码/中间层/ | 抽象和封装、接口定义 |
| 驱动层 | 硬件抽象、寄存器操作、外设配置 | 固件代码/驱动层/ | 硬件相关、性能关键 |
| 初始化层 | 系统引导、时钟配置、外设初始化 | 固件代码/初始化/ | 系统启动、基础配置 |

### 核心模块详解

#### 1. 初始化模块
- **系统时钟配置**：STM32G4系列推荐170MHz
- **外设初始化**：ADC、TIM、SPI、UART等
- **中断优先级设置**：保证控制循环优先级最高
- **全局变量初始化**：系统状态、控制参数等

#### 2. 电流采样模块
- **ADC配置**：推荐使用ADC注入模式，16位精度
- **采样数据滤波**：低通滤波、中值滤波
- **采样偏移校准**：自动零点校准机制
- **过流检测**：硬件和软件双重保护

#### 3. PWM生成模块
- **高级定时器配置**：TIM1或TIM8
- **互补PWM输出**：带死区控制（1-5μs）
- **故障保护功能**：刹车、紧急关断
- **PWM频率优化**：根据应用场景选择（10kHz-20kHz）

#### 4. 位置检测模块
- **编码器接口**：TIM编码器模式，高精度计数
- **霍尔信号解码**：6步换相或120°电角度解码
- **无传感器观测器**：滑模观测器、MRAS观测器
- **数据滤波**：低通滤波、速度估计滤波

#### 5. FOC算法模块
- **坐标变换**：Clarke、Park及其反变换
- **PI控制器**：电流环、速度环、位置环
- **空间矢量调制**：实现高精度电压矢量合成
- **电流环优化**：前馈控制、抗饱和处理

#### 6. 通信模块
- **USART配置**：串口通信协议（如Modbus）
- **CAN总线**：支持多轴协同控制
- **调试接口**：支持实时参数监控和调整
- **上位机通信**：支持GUI监控和控制

#### 7. 保护模块
- **电气保护**：过流、过压、欠压检测
- **温度保护**：电机和驱动过热检测
- **故障诊断**：详细的故障代码和状态指示
- **恢复机制**：故障后安全重启流程

## ⚡ STM32G4系列软件优化

### 硬件加速特性利用

#### 1. CORDIC加速器优化
CORDIC（Coordinate Rotation Digital Computer）加速器可显著提升三角函数计算效率，尤其适合FOC算法中的坐标变换。

```c
// 使用CORDIC加速器计算正弦余弦函数
void CORDIC_SinCos(float theta, float *sin, float *cos)
{
  // 配置CORDIC计算角度
  CORDIC->CSR = CORDIC_FUNCTION_SINE | CORDIC_PRECISION_6CYCLES | 
               CORDIC_SCALE_0 | CORDIC_NBWRITE_1 | CORDIC_NBREAD_2;
  
  // 写入角度值
  CORDIC->WDATA = (int32_t)(theta * (1 << 30) / M_PI);
  
  // 读取计算结果
  *sin = (float)(CORDIC->RDATA) / (1 << 30);
  *cos = (float)(CORDIC->RDATA) / (1 << 30);
}
```

#### 2. 单周期乘法累加（MAC）优化
- 利用Cortex-M4F的单周期MAC指令优化PID计算
- 使用内联汇编或编译器优化选项提升性能
- 对高频执行的计算密集型代码进行特别优化

#### 3. ADC高速采样优化
针对电机控制系统对采样速度和精度的高要求，优化ADC配置以达到最佳性能。

```c
// ADC配置为快速采样模式
void ADC_HighSpeedConfig(void)
{
  // 配置ADC时钟为42MHz
  ADC1_COMMON->CCR |= ADC_CCR_CKMODE_0;
  
  // 配置采样时间为2.5周期
  ADC1->SMPR1 |= ADC_SMPR1_SMP10_0;
  
  // 使能快速通道
  ADC1->CFGR |= ADC_CFGR_FAST_SWITCH;
}
```

#### 4. 高级定时器优化
- 利用STM32G4的TIMx_BDTR寄存器配置高级功能
- 使用TIM的DMA功能减轻CPU负担，提高实时性能
- 配置高级定时器的PWM互补输出和死区控制

### 性能优化技巧

#### 1. 中断处理优化
- 控制中断处理时间在5μs以内，确保实时性能
- 使用快速中断和非嵌套中断机制
- 避免在中断中执行复杂计算，将非关键操作移至主循环

#### 2. 代码优化
- 开启编译器O2优化，平衡性能和调试需求
- 使用内联函数减少函数调用开销
- 对关键路径考虑使用定点数替代浮点数
- 对频繁调用的三角函数考虑查表法优化

#### 3. 内存优化
- 关键数据放入零等待RAM，提高访问速度
- 使用DMA传输大块数据，减少CPU干预
- 合理分配堆栈空间，避免溢出
- 优化变量布局，减少缓存未命中

## 🔄 FOC算法实现详解

### 1. 坐标变换
坐标变换是FOC算法的基础，通过将三相系统转换为两相系统简化控制。

```c
// Clarke变换: 三相静止坐标系 -> 两相静止坐标系
void ClarkeTransform(float Ia, float Ib, float *Ialpha, float *Ibeta)
{
  *Ialpha = Ia;
  *Ibeta = (Ia + 2.0f * Ib) * 0.57735f;  // 1/√3
}

// Park变换: 两相静止坐标系 -> 两相旋转坐标系
void ParkTransform(float Ialpha, float Ibeta, float theta, float *Id, float *Iq)
{
  float sin_theta, cos_theta;
  // 使用CORDIC计算三角函数（实际应用中替换为硬件加速版本）
  CORDIC_SinCos(theta, &sin_theta, &cos_theta);
  
  *Id = Ialpha * cos_theta + Ibeta * sin_theta;
  *Iq = -Ialpha * sin_theta + Ibeta * cos_theta;
}

// 反Park变换: 两相旋转坐标系 -> 两相静止坐标系
void InverseParkTransform(float Vd, float Vq, float theta, float *Valpha, float *Vbeta)
{
  float sin_theta, cos_theta;
  // 使用CORDIC计算三角函数
  CORDIC_SinCos(theta, &sin_theta, &cos_theta);
  
  *Valpha = Vd * cos_theta - Vq * sin_theta;
  *Vbeta = Vd * sin_theta + Vq * cos_theta;
}
```

### 2. PID控制器
PID控制器是电机控制系统的核心组件，实现电流、速度和位置的精确控制。

```c
// PID控制器结构体
typedef struct {
  float Kp;           // 比例增益
  float Ki;           // 积分增益
  float Kd;           // 微分增益
  float dt;           // 采样时间
  float max_output;   // 最大输出
  float min_output;   // 最小输出
  float setpoint;     // 目标值
  float last_error;   // 上一次误差
  float integral;     // 积分值
  bool anti_windup;   // 抗积分饱和使能
} PID_Controller;

// PID控制器初始化
void PID_Init(PID_Controller *pid, float Kp, float Ki, float Kd, float dt, 
              float min_output, float max_output, bool anti_windup)
{
  pid->Kp = Kp;
  pid->Ki = Ki;
  pid->Kd = Kd;
  pid->dt = dt;
  pid->min_output = min_output;
  pid->max_output = max_output;
  pid->setpoint = 0.0f;
  pid->last_error = 0.0f;
  pid->integral = 0.0f;
  pid->anti_windup = anti_windup;
}

// PID控制器计算
float PID_Compute(PID_Controller *pid, float feedback)
{
  float error, derivative, output;
  
  // 计算误差
  error = pid->setpoint - feedback;
  
  // 计算积分（带前向欧拉积分）
  pid->integral += error * pid->dt;
  
  // 计算微分
  derivative = (error - pid->last_error) / pid->dt;
  
  // 计算PID输出
  output = pid->Kp * error + pid->Ki * pid->integral + pid->Kd * derivative;
  
  // 输出限幅
  if (output > pid->max_output) {
    output = pid->max_output;
    // 积分饱和处理
    if (pid->anti_windup && error > 0) {
      pid->integral -= error * pid->dt;
    }
  } else if (output < pid->min_output) {
    output = pid->min_output;
    // 积分饱和处理
    if (pid->anti_windup && error < 0) {
      pid->integral -= error * pid->dt;
    }
  }
  
  // 保存当前误差
  pid->last_error = error;
  
  return output;
}
```

### 3. 空间矢量调制（SVM）
空间矢量调制技术提供了更高的电压利用率和更低的谐波失真，是高性能FOC系统的关键组成部分。

```c
// 限制函数
float constrain(float value, float min, float max)
{
  if (value > max) return max;
  if (value < min) return min;
  return value;
}

// SVM调制函数 - 实现两电平空间矢量调制
void SpaceVectorModulation(float Valpha, float Vbeta, float Vdc, 
                          float *Ta, float *Tb, float *Tc)
{
  float Va, Vb, Vc;           // 三相电压
  float t1, t2, t0;           // 有效矢量和零矢量作用时间
  int sector;                 // 扇区编号
  float tmp, Vbeta_tmp;       // 中间变量
  float Ts = 1.0f;            // PWM周期标准化为1
  
  // 坐标变换和归一化（电压标幺化）
  Valpha = Valpha * 2.0f / Vdc;
  Vbeta = Vbeta * 2.0f / Vdc;
  
  // 计算扇区
  tmp = Valpha * 0.57735f;    // 1/√3
  Vbeta_tmp = Vbeta * 0.5f;   // 1/2
  
  if (Vbeta > 0) {
    if (tmp > Vbeta_tmp) {
      sector = 2;
    } else if (tmp > -Vbeta_tmp) {
      sector = 1;
    } else {
      sector = 6;
    }
  } else {
    if (tmp > -Vbeta_tmp) {
      sector = 5;
    } else if (tmp > Vbeta_tmp) {
      sector = 4;
    } else {
      sector = 3;
    }
  }
  
  // 计算占空比（基于扇区）
  switch (sector) {
    case 1:
      t1 = Vbeta * Ts * 0.86603f;  // √3/2
      t2 = (0.5f * Valpha + 0.86603f * Vbeta) * Ts;
      break;
    case 2:
      t1 = (0.5f * Valpha - 0.86603f * Vbeta) * Ts;
      t2 = -Vbeta * Ts * 0.86603f;
      break;
    case 3:
      t1 = -Valpha * Ts * 0.5f;
      t2 = (-0.5f * Valpha + 0.86603f * Vbeta) * Ts;
      break;
    case 4:
      t1 = (-0.5f * Valpha - 0.86603f * Vbeta) * Ts;
      t2 = Valpha * Ts * 0.5f;
      break;
    case 5:
      t1 = Vbeta * Ts * 0.86603f;
      t2 = (0.5f * Valpha + 0.86603f * Vbeta) * Ts;
      break;
    case 6:
      t1 = (0.5f * Valpha - 0.86603f * Vbeta) * Ts;
      t2 = -Vbeta * Ts * 0.86603f;
      break;
    default:
      t1 = t2 = 0.0f;
      break;
  }
  
  // 计算零矢量时间
  t0 = Ts - t1 - t2;
  
  // 计算各相PWM占空比（中心对齐模式）
  switch (sector) {
    case 1:
      *Ta = (t0 + t1 + t2) * 0.5f;
      *Tb = (t0 + t2) * 0.5f;
      *Tc = t0 * 0.5f;
      break;
    case 2:
      *Ta = (t0 + t1) * 0.5f;
      *Tb = (t0 + t1 + t2) * 0.5f;
      *Tc = t0 * 0.5f;
      break;
    case 3:
      *Ta = t0 * 0.5f;
      *Tb = (t0 + t1 + t2) * 0.5f;
      *Tc = (t0 + t1) * 0.5f;
      break;
    case 4:
      *Ta = t0 * 0.5f;
      *Tb = (t0 + t1) * 0.5f;
      *Tc = (t0 + t1 + t2) * 0.5f;
      break;
    case 5:
      *Ta = (t0 + t2) * 0.5f;
      *Tb = t0 * 0.5f;
      *Tc = (t0 + t1 + t2) * 0.5f;
      break;
    case 6:
      *Ta = (t0 + t1 + t2) * 0.5f;
      *Tb = t0 * 0.5f;
      *Tc = (t0 + t2) * 0.5f;
      break;
    default:
      *Ta = *Tb = *Tc = 0.5f;
      break;
  }
  
  // 限制占空比范围在0-1之间
  *Ta = constrain(*Ta, 0.0f, 1.0f);
  *Tb = constrain(*Tb, 0.0f, 1.0f);
  *Tc = constrain(*Tc, 0.0f, 1.0f);
}

### 4. 无传感器观测器
无传感器控制技术通过算法估计转子位置，避免了机械传感器的使用，降低了系统成本并提高了可靠性。

```c
// 滑模观测器(SMO)参数结构
typedef struct {
  float Kslide;        // 滑模增益参数
  float Ls;            // 定子电感(Ls)
  float Rs;            // 定子电阻(Rs)
  float flux_linkage;  // 永磁体磁链(λf)
  float theta_est;     // 估计角度
  float speed_est;     // 估计速度
  float i_alpha_est;   // 估计α轴电流
  float i_beta_est;    // 估计β轴电流
  float e_alpha;       // α轴电流误差
  float e_beta;        // β轴电流误差
  float z_alpha;       // α轴滑模控制函数
  float z_beta;        // β轴滑模控制函数
  float V_alpha_ext;   // α轴扩展反电动势
  float V_beta_ext;    // β轴扩展反电动势
} SlidingModeObserver;

// 滑模观测器初始化
void SMO_Init(SlidingModeObserver *smo, float Ls, float Rs, float flux_linkage, float Kslide)
{
  smo->Kslide = Kslide;
  smo->Ls = Ls;
  smo->Rs = Rs;
  smo->flux_linkage = flux_linkage;
  smo->theta_est = 0.0f;
  smo->speed_est = 0.0f;
  smo->i_alpha_est = 0.0f;
  smo->i_beta_est = 0.0f;
  smo->e_alpha = 0.0f;
  smo->e_beta = 0.0f;
  smo->z_alpha = 0.0f;
  smo->z_beta = 0.0f;
  smo->V_alpha_ext = 0.0f;
  smo->V_beta_ext = 0.0f;
}

// 滑模观测器符号函数
float sign(float x)
{
  if (x > 0) return 1.0f;
  if (x < 0) return -1.0f;
  return 0.0f;
}

// 滑模观测器更新
void SMO_Update(SlidingModeObserver *smo, float Ia, float Ib, float Va, float Vb, float dt)
{
  // 1. 将三相电流转换为αβ坐标系（假设使用Clarke变换后的电流）
  // 这里Ia和Ib已经是Clarke变换后的电流
  float i_alpha = Ia;
  float i_beta = Ib;
  
  // 2. 计算电流误差
  smo->e_alpha = i_alpha - smo->i_alpha_est;
  smo->e_beta = i_beta - smo->i_beta_est;
  
  // 3. 滑模控制函数（使用符号函数）
  smo->z_alpha = sign(smo->e_alpha);
  smo->z_beta = sign(smo->e_beta);
  
  // 4. 电流观测器状态方程
  float di_alpha_est = (Va - smo->Rs * smo->i_alpha_est - smo->V_alpha_ext) / smo->Ls;
  float di_beta_est = (Vb - smo->Rs * smo->i_beta_est - smo->V_beta_ext) / smo->Ls;
  
  // 5. 更新估计电流
  smo->i_alpha_est += di_alpha_est * dt;
  smo->i_beta_est += di_beta_est * dt;
  
  // 6. 估计扩展反电动势
  smo->V_alpha_ext = smo->Kslide * smo->z_alpha;
  smo->V_beta_ext = smo->Kslide * smo->z_beta;
  
  // 7. 锁相环(PLL)估计速度和位置
  // 使用反正切函数计算角度
  smo->theta_est = atan2f(-smo->V_alpha_ext, smo->V_beta_ext);
  
  // 简单的速度估计（可以使用低通滤波器进一步平滑）
  // 这里应该使用更复杂的PLL结构，此处为简化示例
  static float last_theta_est = 0.0f;
  float delta_theta = smo->theta_est - last_theta_est;
  
  // 处理角度跳变问题
  if (delta_theta > 3.0f) delta_theta -= 2.0f * M_PI;
  else if (delta_theta < -3.0f) delta_theta += 2.0f * M_PI;
  
  // 计算速度
  smo->speed_est = delta_theta / dt;
  
  // 保存当前角度用于下次计算
  last_theta_est = smo->theta_est;
  
  // 8. 归一化角度到[0, 2π]
  if (smo->theta_est < 0.0f) smo->theta_est += 2.0f * M_PI;
  else if (smo->theta_est > 2.0f * M_PI) smo->theta_est -= 2.0f * M_PI;
}
```

## 🔄 典型控制循环实现

电机控制系统的核心是定时执行的控制循环，实现磁场定向控制算法的完整流程。以下是一个高效、稳定的主控制循环实现示例。

```c
// 系统常量定义
#define CURRENT_LOOP_FREQ      10000.0f  // 电流环频率(Hz)
#define SPEED_LOOP_DIVIDER     10        // 速度环分频系数
#define DT                     (1.0f/CURRENT_LOOP_FREQ)  // 采样时间(s)

// 全局控制器和系统状态变量
PID_Controller Id_PID;      // d轴电流控制器
PID_Controller Iq_PID;      // q轴电流控制器
PID_Controller Speed_PID;   // 速度控制器
SlidingModeObserver SMO;    // 滑模观测器
float Id_ref = 0.0f;        // d轴电流参考值（通常为0）
float Iq_ref = 0.0f;        // q轴电流参考值
float Speed_ref = 0.0f;     // 速度参考值

// 初始化系统函数
void MotorControl_Init(void)
{
  // 初始化控制器参数
  PID_Init(&Id_PID, 0.5f, 20.0f, 0.0f, DT, -1.0f, 1.0f, true);
  PID_Init(&Iq_PID, 0.5f, 20.0f, 0.0f, DT, -1.0f, 1.0f, true);
  PID_Init(&Speed_PID, 20.0f, 0.5f, 0.0f, DT*SPEED_LOOP_DIVIDER, -1.0f, 1.0f, true);
  
  // 初始化滑模观测器
  SMO_Init(&SMO, 0.001f, 0.5f, 0.05f, 50.0f); // Ls=1mH, Rs=0.5Ω, λf=0.05Wb, Kslide=50
  
  // 初始化硬件
  InitHardware();
  
  // 启动定时器中断
  StartTimerInterrupt(CURRENT_LOOP_FREQ);
}

// 主控制循环（在定时器中断中执行）
void MotorControlLoop(void)
{
  static uint32_t tick = 0;
  float Ia, Ib, Ialpha, Ibeta, Id, Iq;
  float theta, speed, Valpha, Vbeta, Vdc, Ta, Tb, Tc;
  
  // 1. 电流采样
  Ia = ReadPhaseCurrentA();
  Ib = ReadPhaseCurrentB();
  
  // 2. 获取电压值（母线电压）
  Vdc = ReadDCBusVoltage();
  
  // 3. Clarke变换：三相电流 -> 两相静止坐标系
  ClarkeTransform(Ia, Ib, &Ialpha, &Ibeta);
  
  // 4. 位置和速度检测
  if (SENSORLESS_MODE) {
    // 无传感器模式：使用滑模观测器估计位置和速度
    float Va, Vb;  // 需要获取当前施加的电压矢量
    GetAppliedVoltage(&Va, &Vb);
    SMO_Update(&SMO, Ialpha, Ibeta, Va, Vb, DT);
    theta = SMO.theta_est;
    speed = SMO.speed_est;
  } else {
    // 有传感器模式：直接读取编码器或霍尔传感器
    theta = GetRotorPosition();
    speed = GetRotorSpeed();
  }
  
  // 5. Park变换：两相静止坐标系 -> 两相旋转坐标系
  ParkTransform(Ialpha, Ibeta, theta, &Id, &Iq);
  
  // 6. 电流环PID控制
  // d轴电流控制（通常设置为0，实现最大转矩电流比控制）
  Id_PID.setpoint = Id_ref;
  float Vd_ref = PID_Compute(&Id_PID, Id);
  
  // q轴电流控制（转矩控制）
  Iq_PID.setpoint = Iq_ref;
  float Vq_ref = PID_Compute(&Iq_PID, Iq);
  
  // 7. 反Park变换：两相旋转坐标系 -> 两相静止坐标系
  InverseParkTransform(Vd_ref, Vq_ref, theta, &Valpha, &Vbeta);
  
  // 8. 空间矢量调制(SVM)
  SpaceVectorModulation(Valpha, Vbeta, Vdc, &Ta, &Tb, &Tc);
  
  // 9. 输出PWM
  SetPWM(Ta, Tb, Tc);
  
  // 10. 速度环PID控制（降频执行，降低计算负担）
  if (++tick >= SPEED_LOOP_DIVIDER) {
    tick = 0;
    
    // 速度环控制
    Speed_PID.setpoint = Speed_ref;
    Iq_ref = PID_Compute(&Speed_PID, speed);
    
    // 速度限制
    Iq_ref = constrain(Iq_ref, -MAX_CURRENT_REF, MAX_CURRENT_REF);
    
    // 状态监控和通信（低频执行）
    UpdateMotorState(Id, Iq, speed, theta, Vdc);
  }
  
  // 11. 故障检测和保护
  Fault_t fault = CheckFaultConditions(Vdc, Ia, Ib, GetTemperature());
  if (fault != FAULT_NONE) {
    HandleFault(fault);
  }
}
```

## 🛠️ 开发流程

### 1. 环境搭建

**安装必备软件：**

| 软件名称 | 版本要求 | 用途 |
|---------|---------|------|
| STM32CubeMX | 最新版 | 初始化代码生成、引脚配置 |
| ST Motor Control Workbench | 5.4.0+ | 电机控制算法配置与代码生成 |
| Keil MDK-ARM | V5+ | 代码编译、调试（可选） |
| STM32CubeIDE | 最新版 | 代码编译、调试（推荐） |
| ST-Link驱动 | 最新版 | 调试器驱动 |
| ST电机控制库 | 最新版 | 电机控制功能库 |

### 2. Motor Control Workbench配置

#### 2.1 创建项目
- 选择目标芯片（推荐STM32G431CBT6）
- 配置时钟频率（170MHz）
- 选择电机类型（PMSM或BLDC）
- 选择开发环境（Keil或STM32CubeIDE）

#### 2.2 电机参数配置
- 极对数
- 相电阻（Ω）
- d/q轴电感（mH）
- 额定电流和峰值电流
- 反电动势常数（V/(rad/s)）
- 转动惯量（可选，用于速度环调参）

#### 2.3 控制模式设置
- FOC控制方式（Id=0控制、最大转矩电流比控制等）
- PWM模式（中心对齐模式，频率推荐10kHz-20kHz）
- 采样方式（单电阻、双电阻、三电阻）
- PWM死区时间（推荐1-5μs）

#### 2.4 传感器配置
- 编码器参数（线数、方向、计数模式）
- 霍尔传感器配置（机械角度偏移）
- 无传感器观测器参数（滑模增益、低通滤波系数）

### 3. 代码生成与集成

#### 3.1 生成代码
- 配置外设：ADC、TIM、GPIO、UART等
- 导出初始化代码
- 配置中断向量表和优先级
- 生成底层驱动代码

#### 3.2 代码集成
- 将生成的代码导入到IDE
- 配置编译选项（启用O2优化）
- 添加用户自定义代码
- 集成调试和监控功能

### 4. 调试与参数优化

#### 4.1 基本功能验证
- **硬件连接检查**：确保电机三相接线正确
- **PWM波形验证**：使用示波器检查PWM波形质量
- **电流采样校准**：调整电流采样偏移和增益
- **位置检测验证**：确认编码器/霍尔传感器正常工作

#### 4.2 电机参数辨识
- 使用ST Motor Profiler进行自动参数辨识
- 手动测量和校准关键参数
- 记录辨识结果：相电阻、电感、反电动势常数等
- 参数温度补偿（可选）

#### 4.3 控制器参数整定

**电流环调优指南：**
1. 设置Ki=0，逐渐增加Kp直到出现轻微振荡
2. 将Kp降低到振荡值的70-80%
3. 逐渐增加Ki直到稳态误差消除

**速度环调优指南：**
1. 设置Ki=0, Kd=0，增加Kp直到出现轻微振荡
2. 将Kp降低到振荡值的50-60%
3. 逐渐增加Ki直到负载变化时速度恢复满意
4. 如需改善动态响应，可适量添加Kd

**无传感器控制特殊调优：**
1. 调整观测器增益
2. 优化速度滤波参数
3. 调整启动策略

#### 4.4 性能测试
- **启动性能测试**：验证不同负载下的启动能力
- **动态响应测试**：加减速性能、阶跃响应
- **负载适应性测试**：不同负载条件下的控制性能
- **低速运行测试**：验证低速平稳性和噪音水平

## 🔍 调试技巧与最佳实践

### 1. 调试方法与工具

#### 示波器观测重点
- **PWM波形**：检查占空比范围、死区时间、对称性
- **相电流波形**：观察波形正弦度、幅值、噪声水平
- **相电压波形**：验证电压矢量合成质量
- **母线电压**：检查电压稳定性、纹波大小

#### ST-Link调试技巧
- **实时变量监控**：关注关键状态变量变化趋势
- **数据记录功能**：记录并分析运行数据（避免使用断点）
- **SWV数据跟踪**：使用串行线查看器输出调试信息
- **执行时间分析**：测量关键代码段执行时间

#### 专用调试工具
- **ST Motor Profiler**：自动参数辨识、性能分析
- **电流探头**：高精度电流测量
- **逻辑分析仪**：时序分析和信号完整性检查

### 2. 常见问题排查与解决方案

| 问题现象 | 可能原因 | 解决方案 |
|---------|---------|--------|
| 电机无法启动 | 相序错误 | 调整任意两相接线顺序 |
| | 电流采样异常 | 校准电流采样零点和增益 |
| | 位置检测问题 | 检查编码器接线和方向 |
| | 启动参数不当 | 优化启动策略和参数 |
| 运行不稳定 | PID参数不合适 | 重新整定控制器参数 |
| | 电流采样噪声大 | 增加滤波、屏蔽线缆 |
| | 电源不稳定 | 增加电容滤波、稳压电路 |
| | 机械共振 | 调整控制参数避开共振点 |
| 低速抖动 | 电流纹波大 | 增加PWM频率、优化滤波 |
| | 位置估计不准确 | 改进观测器算法 |
| | 摩擦力影响 | 加入摩擦补偿 |
| 过热问题 | 电流过大 | 检查负载和控制参数 |
| | 死区过大 | 优化死区时间设置 |
| | 驱动电路损耗 | 检查功率器件选择和散热 |

### 3. 软件设计最佳实践

#### 实时性保证
- 控制循环周期固定且足够快（10kHz-20kHz）
- 中断处理时间控制在5μs以内
- 关键计算使用硬件加速（CORDIC、FPU等）
- 非关键任务异步执行，避免阻塞主控制循环

#### 代码质量要求
- **模块化设计**：功能划分为独立模块，低耦合高内聚
- **编码规范**：遵循MISRA C标准，确保代码安全性
- **注释规范**：关键算法和复杂逻辑必须有详细注释
- **可配置性**：使用宏定义和配置文件，便于参数调整
- **可移植性**：硬件抽象层设计，便于移植到不同平台

#### 可靠性与鲁棒性
- **故障检测与保护**：
  - 电气参数监控（过流、过压、欠压）
  - 温度保护（驱动芯片、电机温度）
  - 通信异常处理
- **容错设计**：
  - 关键参数备份和恢复机制
  - 看门狗定时器
  - 异常复位后安全状态处理
- **状态管理**：
  - 清晰的状态机设计
  - 状态转换条件明确
  - 错误恢复策略完善

## 🚀 性能优化建议

### 1. STM32G4硬件特性充分利用
- **CORDIC加速器**：用于高效计算三角函数
- **DSP指令集**：利用SIMD指令优化向量运算
- **单周期乘法累加**：加速PID控制器计算
- **FPU浮点单元**：提升浮点运算性能
- **高级定时器特性**：使用硬件PWM生成减轻CPU负担

### 2. 控制环频率优化

**推荐频率配置：**
| 控制环 | 频率范围 | 目的 |
|-------|---------|------|
| 电流环 | 10kHz-20kHz | 精确电流控制，快速响应 |
| 速度环 | 1kHz-5kHz | 良好的动态响应和稳定性 |
| 位置环 | 100Hz-500Hz | 满足大多数应用的位置精度 |
| 通信和监控 | 10Hz-100Hz | 系统状态反馈和参数调整 |

### 3. 内存优化技巧
- **内存分配**：将关键数据放入零等待RAM
- **数据类型选择**：
  - 控制算法：根据精度要求选择float或int32_t
  - 标志位：使用位域或布尔类型节省空间
- **缓存优化**：
  - 关键数据结构对齐到缓存行边界
  - 避免频繁的大内存块分配和释放
- **变量访问模式**：顺序访问提高缓存命中率

### 4. 算法优化策略
- **计算密集型优化**：
  - 查表法替代复杂函数计算
  - 分段线性近似简化计算
- **控制算法简化**：
  - 前馈控制减少误差积累
  - 自适应参数调整提升性能
- **数值计算优化**：
  - 使用定点数运算（资源受限平台）
  - 使用Q格式表示小数

## 🛠️ 推荐开发工具

| 工具类型 | 工具名称 | 用途 | 推荐指数 |
|---------|---------|------|--------|
| 电机控制专用 | STM32 Motor Control Workbench 5.4.0+ | 电机控制算法配置与代码生成 | ⭐⭐⭐⭐⭐ |
| 集成开发环境 | STM32CubeIDE | 代码开发、编译、调试 | ⭐⭐⭐⭐⭐ |
| 集成开发环境 | Keil MDK-ARM V5 | 代码开发、编译、调试（传统选择） | ⭐⭐⭐⭐ |
| 调试器 | ST-Link/V3 | 程序下载、实时调试 | ⭐⭐⭐⭐⭐ |
| 电机测试 | ST Motor Profiler | 电机参数辨识、性能分析 | ⭐⭐⭐⭐⭐ |
| 版本控制 | Git + GitHub/Gitee | 代码管理、协作开发 | ⭐⭐⭐⭐⭐ |
| 文档工具 | Markdown编辑器 | 技术文档编写 | ⭐⭐⭐⭐ |
| 代码质量 | SonarQube | 静态代码分析、质量检查 | ⭐⭐⭐⭐ |
| 仿真工具 | MATLAB/Simulink | 算法仿真与验证 | ⭐⭐⭐⭐ |
| 电气测量 | 示波器、万用表 | 信号测量与分析 | ⭐⭐⭐⭐⭐ |
| 电机测试 | 功率分析仪 | 电机效率与性能测试 | ⭐⭐⭐⭐ |

## 📚 参考资源

### 官方文档
- [STM32G4系列参考手册](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) - STM32G4系列微控制器详细参考资料
- [STM32G4数据手册](https://www.st.com/resource/en/datasheet/stm32g431xx.pdf) - 芯片电气特性和封装信息
- [ST电机控制库用户手册](https://www.st.com/resource/en/user_manual/um1907-stm32-motor-control-sdk-stmicroelectronics.pdf) - ST电机控制SDK使用指南
- [ST Motor Control Workbench使用指南](https://www.st.com/resource/en/user_manual/um2609-stm32-motor-control-workbench-stmicroelectronics.pdf) - 配置工具详细教程

### 技术书籍
- 《现代电机控制技术》 - 张琛编著
- 《永磁同步电机矢量控制技术》 - 刘军等编著
- 《DSP在电机控制中的应用》 - 王晓明编著

### 开源项目
- [SimpleFOC](https://github.com/simplefoc) - 开源电机控制库
- [STM32 Motor Control Examples](https://github.com/STMicroelectronics/stm32-motor-control-examples) - ST官方示例代码

### 在线资源
- [ST Motor Control社区](https://community.st.com/s/topic/0TO0X000000BSqcWAG/motor-control) - 技术讨论和问题解答
- [电机控制技术论坛](https://bbs.21ic.com/forum-414-1.html) - 国内电机控制交流社区

---

## 📝 免责声明

本文档提供的电机控制软件设计仅供参考。在实际应用中，用户需要根据具体硬件平台、电机参数和应用场景进行适当调整和测试。使用本设计时请确保充分测试，特别是在高功率、高精度或安全关键的应用场合。

**安全提示**：电机控制涉及高电压和大电流，操作时请务必遵守相关安全规范，确保人身和设备安全。