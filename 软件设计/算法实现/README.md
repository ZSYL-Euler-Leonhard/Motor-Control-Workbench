# 电机控制算法实现

<div align="center">
  <img src="https://img.shields.io/badge/Algorithm-FOC%20Control-blue.svg" />
  <img src="https://img.shields.io/badge/Platform-STM32G4-green.svg" />
  <img src="https://img.shields.io/badge/Type-Embedded%20C-orange.svg" />
  <img src="https://img.shields.io/badge/Performance-High%20Speed-red.svg" />
</div>

## 📋 项目概述

本目录包含电机控制系统的核心算法实现，是整个电机控制工作台的技术核心，专注于高性能磁场定向控制（FOC）算法的软件实现。这些算法为精确的电流、速度和位置控制提供了数学基础和代码实现，是实现高性能电机驱动的关键。

- **完整FOC实现**：提供从坐标变换到SVM调制的全套算法
- **多种控制策略**：支持Id=0、MTPA等多种控制策略
- **无传感器技术**：包含滑模观测器等无传感器算法
- **参数辨识**：实现电机参数离线辨识功能
- **性能优化**：定点数优化、三角函数优化等实时性优化方法

## 🎯 算法架构与性能指标

### 算法架构概述

```
┌─────────────────────────────────────────────────────────────────┐
│                     电机控制算法架构                             │
├───────────┬─────────────┬────────────┬────────────┬────────────┤
│ 控制策略  │   FOC核心   │  调节器    │ 观测器     │ 参数辨识   │
│ (MTPA等)  │ (坐标变换)  │  (PI/PID)  │ (SMO等)    │ 算法       │
└───────────┴─────────────┴────────────┴────────────┴────────────┘
```

### 性能指标

| 指标类型 | 目标值 | 实现方法 | 备注 |
|---------|-------|---------|------|
| 电流环频率 | 10-20kHz | 优化的PI控制器 | 高性能STM32G4平台 |
| 速度环频率 | 1-5kHz | 级联PID控制 | 根据应用需求可配置 |
| 位置环频率 | 100Hz-1kHz | 级联PID控制 | 根据应用需求可配置 |
| 算法延迟 | <5μs | 定点数优化、查表法 | 关键路径优化 |
| 资源占用 | <10KB Flash<br><5KB RAM | 模块化设计 | 可根据需求裁剪

## 📂 目录结构

```
├── FOC核心/         # FOC算法核心实现
│   ├── clarke_park.c/h     # Clarke变换和Park变换
│   ├── svm.c/h             # 空间矢量调制
│   ├── foc_control.c/h     # FOC主控制逻辑
│   └── math_utils.c/h      # 数学工具函数
├── PID控制/         # PID控制器实现
│   ├── pid.c/h             # 标准PID控制器
│   ├── pi_controller.c/h   # 电流环PI控制器
│   └── pid_tuning.c/h      # PID参数自整定
├── 观测器/          # 无传感器观测器
│   ├── smo.c/h             # 滑模观测器
│   ├── observer_utils.c/h  # 观测器辅助函数
│   └── phase_lock.c/h      # 锁相环实现
└── 参数配置/        # 电机参数和控制器参数
    ├── motor_params.c/h    # 电机参数定义
    ├── control_params.c/h  # 控制器参数配置
    └── params_ident.c/h    # 参数辨识算法
```

### 模块功能说明

| 模块名称 | 主要职责 | 文件位置 | 关键算法 |
|---------|---------|---------|---------|
| **FOC核心** | 实现磁场定向控制算法 | FOC核心/ | Clarke变换、Park变换、SVM调制 |
| **PID控制** | 提供各类闭环控制器 | PID控制/ | 标准PID、PI控制器、参数自整定 |
| **观测器** | 实现无传感器位置观测 | 观测器/ | 滑模观测器、锁相环 |
| **参数配置** | 电机参数定义和辨识 | 参数配置/ | 电阻、电感、磁链辨识 |

## 🔧 FOC核心算法

### 1. 坐标变换

#### Clarke变换

将三相静止坐标系（a, b, c）转换为两相静止坐标系（α, β），是FOC算法的第一步变换。

**数学原理**：
```
Iα = Ia
Iβ = (Ia + 2Ib) / √3
```

**实现代码**：
```c
/**
 * @brief Clarke变换：三相电流 -> 两相电流
 * @param Ia - 相A电流
 * @param Ib - 相B电流
 * @param Ic - 相C电流
 * @param Ialpha - α轴电流输出
 * @param Ibeta - β轴电流输出
 */
void ClarkeTransform(float Ia, float Ib, float Ic, float *Ialpha, float *Ibeta)
{
    // 由于Ia + Ib + Ic = 0，可以只用两相电流计算
    *Ialpha = Ia;
    *Ibeta = (Ia + 2.0f * Ib) * 0.57735f;  // 1/√3
}
```

**优化说明**：在实际应用中，由于Ia + Ib + Ic = 0，只需采样两相电流即可完成变换，节省采样通道。
```

#### Park变换

将两相静止坐标系（α, β）转换为两相旋转坐标系（d, q），实现电流的解耦控制。

**数学原理**：
```
Id = Iα·cosθ - Iβ·sinθ
Iq = Iα·sinθ + Iβ·cosθ
```

**实现代码**：
```c
/**
 * @brief Park变换：两相静止坐标 -> 两相旋转坐标
 * @param Ialpha - α轴电流
 * @param Ibeta - β轴电流
 * @param theta - 转子角度（电角度）
 * @param Id - d轴电流输出
 * @param Iq - q轴电流输出
 */
void ParkTransform(float Ialpha, float Ibeta, float theta, float *Id, float *Iq)
{
    float sin_theta = arm_sin_f32(theta);
    float cos_theta = arm_cos_f32(theta);
    
    *Id = Ialpha * cos_theta + Ibeta * sin_theta;
    *Iq = -Ialpha * sin_theta + Ibeta * cos_theta;
}
```

**优化说明**：三角函数计算是性能瓶颈，可以使用CORDIC加速器或查表法优化。
```

#### 反Park变换

将两相旋转坐标系（d, q）转换为两相静止坐标系（α, β），为后续SVM调制做准备。

**数学原理**：
```
Vα = Vd·cosθ - Vq·sinθ
Vβ = Vd·sinθ + Vq·cosθ
```

**实现代码**：
```c
/**
 * @brief 反Park变换：两相旋转坐标 -> 两相静止坐标
 * @param Vd - d轴电压
 * @param Vq - q轴电压
 * @param theta - 转子角度（电角度）
 * @param Valpha - α轴电压输出
 * @param Vbeta - β轴电压输出
 */
void InverseParkTransform(float Vd, float Vq, float theta, float *Valpha, float *Vbeta)
{
    float sin_theta = arm_sin_f32(theta);
    float cos_theta = arm_cos_f32(theta);
    
    *Valpha = Vd * cos_theta - Vq * sin_theta;
    *Vbeta = Vd * sin_theta + Vq * cos_theta;
}
```

**应用说明**：该变换将电流环控制器的输出转换为电压矢量，用于SVM调制。
```

### 2. 空间矢量调制（SVM）

空间矢量调制是FOC算法的核心部分，用于生成三相PWM信号，相比正弦波调制可提高直流母线电压利用率约15.5%。

**SVM工作原理**：
1. 确定电压矢量所在扇区
2. 计算相邻基本电压矢量的作用时间
3. 计算零矢量作用时间
4. 生成PWM波形

**实现代码**：
```c
/**
 * @brief 空间矢量调制
 * @param Valpha - α轴电压
 * @param Vbeta - β轴电压
 * @param Vdc - 直流母线电压
 * @param Ta - 相A占空比输出
 * @param Tb - 相B占空比输出
 * @param Tc - 相C占空比输出
 */
void SpaceVectorModulation(float Valpha, float Vbeta, float Vdc, 
                          float *Ta, float *Tb, float *Tc)
{
    float t1, t2, t0;  // 有效矢量和零矢量作用时间
    int sector;        // 扇区编号
    
    // 计算扇区
    float tmp = Valpha * 0.57735f;  // 1/√3
    float Vbeta_tmp = Vbeta * 0.5f;  // 1/2
    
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
    
    // 计算基本电压矢量作用时间
    float Uref = sqrtf(Valpha * Valpha + Vbeta * Vbeta);
    float angle = atan2f(Vbeta, Valpha);
    float t1 = (2.0f * Uref / Vdc) * sinf(PI/3.0f - fmodf(angle, 2.0f*PI/6.0f));
    float t2 = (2.0f * Uref / Vdc) * sinf(fmodf(angle, 2.0f*PI/6.0f));
    float t0 = 1.0f - t1 - t2;
    
    // 根据扇区计算各相占空比
    switch (sector) {
        case 1:
            *Ta = 0.5f * t0 + t1 + t2;
            *Tb = 0.5f * t0 + t2;
            *Tc = 0.5f * t0;
            break;
        case 2:
            *Ta = 0.5f * t0 + t1;
            *Tb = 0.5f * t0 + t1 + t2;
            *Tc = 0.5f * t0;
            break;
        // ... 其他扇区类似计算
    }
    
    // 限制占空比范围
    *Ta = constrain(*Ta, 0.0f, 1.0f);
    *Tb = constrain(*Tb, 0.0f, 1.0f);
    *Tc = constrain(*Tc, 0.0f, 1.0f);
}
```

**SVM实现流程图**：
```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   确定扇区     │ ──>  │ 计算矢量作用时间 │ ──>  │ 生成PWM波形    │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

**性能优化**：
- 使用查找表替代三角函数计算
- 预计算常数，避免重复计算
- 使用定点数运算提高实时性
```

## 🎯 PID控制算法

### 1. 标准PID控制器

PID控制器是电机控制中最常用的闭环控制算法，本实现包含抗积分饱和、微分先行等优化特性。

**PID控制原理**：
```
U(t) = Kp·e(t) + Ki·∫e(t)dt + Kd·de(t)/dt
```

**实现代码**：
```c
/**
 * @brief PID控制器结构体
 */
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
    float last_feedback; // 上一次反馈值（用于微分计算）
} PID_Controller;

/**
 * @brief 初始化PID控制器
 * @param pid - PID控制器指针
 * @param Kp - 比例增益
 * @param Ki - 积分增益
 * @param Kd - 微分增益
 * @param dt - 采样时间
 * @param max_output - 最大输出
 * @param min_output - 最小输出
 */
void PID_Init(PID_Controller *pid, float Kp, float Ki, float Kd, float dt, 
             float max_output, float min_output)
{
    pid->Kp = Kp;
    pid->Ki = Ki;
    pid->Kd = Kd;
    pid->dt = dt;
    pid->max_output = max_output;
    pid->min_output = min_output;
    pid->setpoint = 0.0f;
    pid->last_error = 0.0f;
    pid->integral = 0.0f;
    pid->last_feedback = 0.0f;
}

/**
 * @brief PID控制器计算
 * @param pid - PID控制器指针
 * @param feedback - 反馈值
 * @return PID输出
 */
float PID_Compute(PID_Controller *pid, float feedback)
{
    float error, derivative, output;
    
    // 计算误差
    error = pid->setpoint - feedback;
    
    // 计算积分（带积分饱和处理）
    pid->integral += error * pid->dt;
    
    // 计算微分（使用微分先行）
    derivative = (feedback - pid->last_feedback) / pid->dt;
    pid->last_feedback = feedback;
    
    // 计算PID输出
    output = pid->Kp * error + pid->Ki * pid->integral - pid->Kd * derivative;
    
    // 输出限幅
    if (output > pid->max_output) {
        output = pid->max_output;
        // 积分饱和处理（抗积分饱和）
        if (error > 0) {
            pid->integral -= error * pid->dt;
        }
    } else if (output < pid->min_output) {
        output = pid->min_output;
        // 积分饱和处理
        if (error < 0) {
            pid->integral -= error * pid->dt;
        }
    }
    
    // 保存当前误差
    pid->last_error = error;
    
    return output;
}
```

**优化特性**：
- 微分先行：减小噪声对微分环节的影响
- 积分饱和处理：防止积分饱和导致的控制滞后
- 输出限幅：确保输出在安全范围内
```

### 2. 电流环PI控制器

电流环是FOC控制的内环，通常使用PI控制器，因为电流的动态响应较快且无需求导环节。

**电流环特性**：
- 高带宽要求：通常需要10kHz以上的控制频率
- 快速响应：要求在几微秒内完成计算
- 精确控制：直接影响电机控制性能

**实现代码**：
```c
/**
 * @brief 电流环PI控制器结构体
 */
typedef struct {
    float Kp;           // 比例增益
    float Ki;           // 积分增益
    float dt;           // 采样时间
    float max_output;   // 最大输出
    float min_output;   // 最小输出
    float setpoint;     // 目标值
    float integral;     // 积分值
} Current_PI_Controller;

/**
 * @brief 电流环PI控制器计算
 * @param pi - PI控制器指针
 * @param feedback - 反馈值
 * @return PI输出
 */
float CurrentPI_Compute(Current_PI_Controller *pi, float feedback)
{
    float error, output;
    
    // 计算误差
    error = pi->setpoint - feedback;
    
    // 计算积分
    pi->integral += pi->Ki * error * pi->dt;
    
    // 计算比例项
    float p_term = pi->Kp * error;
    
    // 计算输出
    output = p_term + pi->integral;
    
    // 输出限幅和积分饱和处理
    if (output > pi->max_output) {
        output = pi->max_output;
        // 积分限幅
        if (pi->integral > pi->max_output) {
            pi->integral = pi->max_output;
        }
    } else if (output < pi->min_output) {
        output = pi->min_output;
        // 积分限幅
        if (pi->integral < pi->min_output) {
            pi->integral = pi->min_output;
        }
    }
    
    return output;
}
```

**参数整定建议**：
- 比例增益Kp：根据电机电感和电阻参数计算
- 积分增益Ki：根据系统带宽要求设置
- 带宽设计：电流环带宽通常为开关频率的1/5-1/10
```

## 🔍 无传感器观测器

### 1. 滑模观测器（SMO）

滑模观测器是一种常用的无传感器位置观测方法，具有鲁棒性强、对参数变化不敏感的特点，特别适合中高速运行的无传感器控制。

**SMO工作原理**：
1. 构建电机电流观测模型
2. 使用滑模控制律驱动观测电流跟踪实际电流
3. 从滑模面提取反电动势信息
4. 通过锁相环（PLL）估计转子位置和速度

**实现代码**：
```c
/**
 * @brief 滑模观测器结构体
 */
typedef struct {
    float Rs;           // 定子电阻
    float Ls;           // 定子电感
    float flux_linkage; // 永磁体磁链
    float Kslide;       // 滑模增益
    float Ts;           // 采样时间
    
    // 状态变量
    float Ialpha_est;   // 估计的α轴电流
    float Ibeta_est;    // 估计的β轴电流
    float Valpha_err;   // α轴电压误差
    float Vbeta_err;    // β轴电压误差
    
    // 输出变量
    float theta_est;    // 估计的转子角度
    float speed_est;    // 估计的转子速度
} SlidingModeObserver;

/**
 * @brief 滑模观测器初始化
 * @param smo - 滑模观测器指针
 * @param Rs - 定子电阻
 * @param Ls - 定子电感
 * @param flux_linkage - 永磁体磁链
 * @param Kslide - 滑模增益
 * @param Ts - 采样时间
 */
void SMO_Init(SlidingModeObserver *smo, float Rs, float Ls, float flux_linkage, 
             float Kslide, float Ts)
{
    smo->Rs = Rs;
    smo->Ls = Ls;
    smo->flux_linkage = flux_linkage;
    smo->Kslide = Kslide;
    smo->Ts = Ts;
    
    // 初始化状态变量
    smo->Ialpha_est = 0.0f;
    smo->Ibeta_est = 0.0f;
    smo->Valpha_err = 0.0f;
    smo->Vbeta_err = 0.0f;
    smo->theta_est = 0.0f;
    smo->speed_est = 0.0f;
}

/**
 * @brief 滑模观测器更新
 * @param smo - 滑模观测器指针
 * @param Valpha - α轴电压
 * @param Vbeta - β轴电压
 * @param Ialpha - α轴电流
 * @param Ibeta - β轴电流
 */
void SMO_Update(SlidingModeObserver *smo, float Valpha, float Vbeta, 
               float Ialpha, float Ibeta)
{
    // 计算滑模控制量（使用符号函数）
    float sig_alpha = (Ialpha - smo->Ialpha_est) > 0 ? 1.0f : -1.0f;
    float sig_beta = (Ibeta - smo->Ibeta_est) > 0 ? 1.0f : -1.0f;
    
    // 滑模控制器输出
    float Zalpha = smo->Kslide * sig_alpha;
    float Zbeta = smo->Kslide * sig_beta;
    
    // 更新观测器状态
    float dIalpha_est = (Valpha - smo->Rs * smo->Ialpha_est + Zalpha - Zbeta * smo->speed_est) / smo->Ls;
    float dIbeta_est = (Vbeta - smo->Rs * smo->Ibeta_est + Zbeta + Zalpha * smo->speed_est) / smo->Ls;
    
    smo->Ialpha_est += dIalpha_est * smo->Ts;
    smo->Ibeta_est += dIbeta_est * smo->Ts;
    
    // 估计反电动势（简化版本）
    float Ealpha_est = Zalpha;
    float Ebeta_est = Zbeta;
    
    // 锁相环估计角度和速度
    // ... 锁相环实现代码
}
```

**SMO性能优化**：
- 使用饱和函数替代符号函数，减少抖振
- 加入低通滤波器平滑反电动势估计
- 动态调整滑模增益，适应不同转速
- 结合高频注入技术，提高低速观测精度
```

## 📊 电机参数辨识

### 1. 离线参数辨识

准确的电机参数是实现高性能控制的基础，本模块实现了常用的电机参数离线辨识方法。

**电机参数结构体**：
```c
/**
 * @brief 电机参数结构体
 */
typedef struct {
    float Rs;           // 定子电阻 (Ω)
    float Ld;           // d轴电感 (H)
    float Lq;           // q轴电感 (H)
    float flux_linkage; // 永磁体磁链 (Wb)
    float pole_pairs;   // 极对数
    float J;            // 转动惯量 (kg·m²)
    float B;            // 粘性摩擦系数 (N·m·s/rad)
} Motor_Params;
```

**电阻辨识（直流注入法）**：
```c
/**
 * @brief 电阻辨识（直流注入法）
 * @param motor - 电机参数指针
 * @param I_dc - 注入直流电流
 * @param V_dc - 测得的直流电压
 */
void IdentifyResistance(Motor_Params *motor, float I_dc, float V_dc)
{
    motor->Rs = V_dc / I_dc;
}
```

**电感辨识（正弦电流注入法）**：
```c
/**
 * @brief 电感辨识（正弦电流注入法）
 * @param motor - 电机参数指针
 * @param I_amplitude - 正弦电流幅值
 * @param V_amplitude - 正弦电压幅值
 * @param frequency - 注入频率
 */
void IdentifyInductance(Motor_Params *motor, float I_amplitude, float V_amplitude, float frequency)
{
    float omega = 2.0f * PI * frequency;
    float Z = V_amplitude / I_amplitude;  // 阻抗
    
    // 假设Rs已知，计算感抗
    float X = sqrtf(Z * Z - motor->Rs * motor->Rs);
    
    // 计算电感
    motor->Ld = X / omega;
    motor->Lq = motor->Ld;  // 假设Ld = Lq（对于表面贴装式电机）
}
```

**反电动势常数辨识**：
```c
/**
 * @brief 反电动势常数辨识
 * @param motor - 电机参数指针
 * @param speed - 电机速度 (rad/s)
 * @param V_line_to_line - 线电压 (V)
 */
void IdentifyBackEMF(Motor_Params *motor, float speed, float V_line_to_line)
{
    // 线电压转相电压
    float V_phase = V_line_to_line / sqrtf(3.0f);
    
    // 反电动势常数
    motor->flux_linkage = V_phase / (speed * motor->pole_pairs);
}
```

**参数辨识流程**：
```
1. 直流注入测电阻 → 2. 正弦注入测电感 → 3. 空载旋转测反电动势 → 4. 参数验证
```

**注意事项**：
- 电阻辨识时需考虑温度影响
- 电感辨识应分别在d轴和q轴上进行
- 反电动势辨识需在不同转速下进行多次测量取平均值
```

## 🎮 控制策略

### 1. Id=0控制

最常用的FOC控制策略，适用于大多数应用场景，实现简单且性能良好。

**控制原理**：将d轴电流设置为零，只通过q轴电流控制转矩，适用于表面贴装式永磁同步电机。

**实现代码**：
```c
/**
 * @brief Id=0控制策略
 * @param foc - FOC控制器指针
 * @param torque_ref - 转矩参考值
 */
void IdZeroControl(FOC_Controller *foc, float torque_ref)
{
    // Id参考设置为0
    foc->Id_ref = 0.0f;
    
    // Iq参考与转矩成正比
    foc->Iq_ref = torque_ref / (1.5f * foc->motor.pole_pairs * foc->motor.flux_linkage);
    
    // 限制Iq参考值
    foc->Iq_ref = constrain(foc->Iq_ref, -foc->motor.max_current, foc->motor.max_current);
}
```

**适用场景**：
- 一般工业驱动应用
- 对效率要求不是特别高的场合
- 控制实现资源受限的系统
```

### 2. 最大转矩电流比（MTPA）控制

最大转矩电流比控制是一种高效控制策略，在给定转矩下使定子电流最小，从而提高系统效率。

**控制原理**：对于内置式永磁同步电机，通过注入负的d轴电流，利用磁阻转矩提高转矩电流比。

**MTPA条件**：
```
Id = -ψf(Lq-Ld)/(2(Ld²-LdLq+Lq²))
```

**实现代码**：
```c
/**
 * @brief 最大转矩电流比控制
 * @param foc - FOC控制器指针
 * @param torque_ref - 转矩参考值
 */
void MTPAControl(FOC_Controller *foc, float torque_ref)
{
    // 计算MTPA下的Id和Iq
    float Ld = foc->motor.Ld;
    float Lq = foc->motor.Lq;
    float psi_f = foc->motor.flux_linkage;
    float p = foc->motor.pole_pairs;
    
    // MTPA条件：Id/Iq = (Lq-Ld)/Lq * psi_f/(2*(Lq-Ld)*Iq)
    // 简化计算
    float Iq_squared = torque_ref * torque_ref / (1.5f * p * p * (psi_f * psi_f + (Ld - Lq) * (3.0f * Ld - Lq) * Iq_squared));
    float Iq = sqrtf(Iq_squared);
    float Id = -psi_f * (Lq - Ld) / (2.0f * (Ld * Ld - Ld * Lq + Lq * Lq));
    
    // 设置参考值
    foc->Id_ref = Id;
    foc->Iq_ref = Iq;
    
    // 限制电流
    foc->Id_ref = constrain(foc->Id_ref, -foc->motor.max_current, foc->motor.max_current);
    foc->Iq_ref = constrain(foc->Iq_ref, -foc->motor.max_current, foc->motor.max_current);
}
```

**优势**：
- 提高系统效率约5-15%
- 降低铜损耗和温升
- 提高电机出力

**适用场景**：
- 对效率要求较高的应用
- 内置式永磁同步电机（IPMSM）
- 长时间运行的系统
```

## ⚡ 算法优化

### 1. 定点数优化

对于资源受限的平台，使用定点数替代浮点数运算可显著提高运算速度和降低资源占用。

**定点数表示**：
- Q15格式：1位符号位，15位小数位
- 数值范围：-1.0 到 0.9999695
- 精度：约0.0000305

**定点数宏定义**：
```c
// 定点数宏定义
#define Q15_SHIFT 15
#define Q15_MAX (1 << Q15_SHIFT)
#define Q15_MIN -(1 << Q15_SHIFT)

// 浮点转定点
#define FLOAT_TO_Q15(x) ((int32_t)((x) * (1 << Q15_SHIFT)))

// 定点转浮点
#define Q15_TO_FLOAT(x) ((float)(x) / (1 << Q15_SHIFT))

// 定点乘法（Q15 * Q15 = Q15）
#define Q15_MUL(a, b) (((int32_t)(a) * (int32_t)(b)) >> Q15_SHIFT)
```

**优化效果**：
- 运算速度提升3-5倍
- Flash占用减少约20%
- RAM占用减少约30%

### 2. 三角函数优化

三角函数计算是FOC算法中的性能瓶颈，可通过硬件加速器或查表法进行优化。

**CORDIC加速器优化**：
```c
/**
 * @brief 使用CORDIC加速器计算正弦和余弦
 * @param theta - 角度（弧度）
 * @param sin_theta - 正弦值输出
 * @param cos_theta - 余弦值输出
 */
void FastSinCos(float theta, float *sin_theta, float *cos_theta)
{
    // 配置CORDIC
    CORDIC->CSR = CORDIC_FUNCTION_SINE | CORDIC_PRECISION_6CYCLES | 
                 CORDIC_SCALE_0 | CORDIC_NBWRITE_1 | CORDIC_NBREAD_2;
    
    // 写入角度（归一化到-π到π）
    theta = fmodf(theta, 2.0f * PI);
    if (theta < -PI) theta += 2.0f * PI;
    if (theta > PI) theta -= 2.0f * PI;
    
    // 转换为CORDIC格式（-1到1范围映射到-2^30到2^30）
    int32_t angle = (int32_t)(theta * (1 << 30) / PI);
    
    // 计算正弦
    CORDIC->WDATA = angle;
    *sin_theta = (float)CORDIC->RDATA / (1 << 30);
    
    // 计算余弦
    CORDIC->WDATA = angle + (1 << 29);  // +π/2
    *cos_theta = (float)CORDIC->RDATA / (1 << 30);
}
```

**查表法优化**：
- 预先计算三角函数值表
- 使用线性插值提高精度
- 适用于不支持CORDIC的平台

**其他优化技巧**：
- 使用内联函数减少函数调用开销
- 预计算常数，避免重复计算
- 使用SIMD指令集并行计算
- 减少内存访问，提高缓存命中率
```

## 🧪 算法测试与验证

### 1. 单元测试

为每个算法模块编写单元测试，验证算法的正确性和鲁棒性。

**测试框架**：
- 使用Unity测试框架
- 覆盖正常、边界和异常情况
- 自动化测试流程

**测试用例示例**：
```c
void test_ClarkeTransform(void)
{
    float Ialpha, Ibeta;
    
    // 测试正常情况
    ClarkeTransform(1.0f, 0.0f, -1.0f, &Ialpha, &Ibeta);
    TEST_ASSERT_FLOAT_WITHIN(0.001f, 1.0f, Ialpha);
    TEST_ASSERT_FLOAT_WITHIN(0.001f, 0.57735f, Ibeta);
    
    // 测试边界情况
    ClarkeTransform(0.0f, 0.0f, 0.0f, &Ialpha, &Ibeta);
    TEST_ASSERT_FLOAT_WITHIN(0.001f, 0.0f, Ialpha);
    TEST_ASSERT_FLOAT_WITHIN(0.001f, 0.0f, Ibeta);
}
```

### 2. 仿真测试

使用MATLAB/Simulink进行算法仿真，验证控制效果和性能。

**仿真步骤**：
1. 建立电机模型
2. 实现控制算法
3. 设置仿真参数
4. 运行仿真并分析结果
5. 优化算法参数

**仿真指标**：
- 稳态精度
- 动态响应时间
- 超调量
- 抗干扰能力

### 3. 实机测试

在实际硬件平台上进行测试，调整参数并验证性能。

**测试流程**：
1. 硬件连接和初始化
2. 参数配置和校准
3. 功能测试（启动、运行、停止）
4. 性能测试（速度范围、负载能力）
5. 可靠性测试（长时间运行、温度测试）

**测试工具**：
- 示波器：测量电流、电压波形
- 功率分析仪：测量效率和功率因数
- 转速计：测量实际转速
- 温度传感器：监测系统温度

## 📚 参考资源

### 官方文档
- [ST电机控制库文档](https://www.st.com/en/embedded-software/x-cube-mcsdk.html)
- [STM32G4系列参考手册](https://www.st.com/resource/en/reference_manual/dm00370451-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [ARM CMSIS-DSP库文档](https://www.keil.com/pack/doc/CMSIS/DSP/html/index.html)

### 技术资料
- [FOC控制理论基础](https://www.mathworks.com/help/mcb/gs/field-oriented-control-foc.html)
- [滑模观测器设计与实现](https://ieeexplore.ieee.org/document/7430752)
- [电机参数辨识方法研究](https://ieeexplore.ieee.org/document/6032164)
- [MTPA控制策略优化](https://ieeexplore.ieee.org/document/5280448)

### 开源项目
- [SimpleFOC](https://github.com/simplefoc)
- [MotorControlSDK](https://github.com/STMicroelectronics/stm32-motor-control-sdk)
- [ESP32-FOC](https://github.com/EFeru/esp32-foc)

## 📝 免责声明

本算法实现仅供参考和学习使用，实际应用时请根据具体需求进行适当调整和验证。在实际电机控制系统中，务必进行充分的安全测试和验证，确保系统稳定可靠运行。