# SINS-Initial-Alignment (捷联惯导初始对准算法研究与 Python 实现)

本项目基于 Python 科学计算生态（`pyins`, `numpy`, `scipy`, `pandas`, `matplotlib`），实现了捷联惯性导航系统（SINS）在**静基座**与**摇摆基座（如船舶海浪晃动）**下的高精度初始粗对准与精对准算法。

> [!NOTE]
> **📊 数据来源说明**：
> 本项目所使用的实测高精度惯导数据集（静基座数据 `ts_static.mat` 与摇摆基座数据 `ts_imo_rot.mat`）均下载自**西北工业大学严恭敏教授的 PSINS 官方网站**（[PSINS 官网：http://www.psins.org.cn/](http://www.psins.org.cn/)）。
> 本项目旨在通过 Python 工具链对 PSINS 初始对准算法进行高保真复现与分析验证，为捷联惯导学习提供便捷、可视化的 Python 仿真研究平台。

---

## 🌟 项目主要特性与算法

1. **静基座双矢量解析粗对准**
   * 采用**双矢量定姿算法（TRIAD）**，利用重力矢量 $g^b$ 和地球自转角速度 $\omega_{ie}^b$ 的测量平均值构建正交基，求解常值姿态矩阵 $C_b^n$。
   * 支持航向角的全方位映射（$-180^\circ \sim 180^\circ$）。

2. **摇摆基座严密凝固惯性系粗对准**
   * 针对基座晃动干扰，采用**凝固惯性系对准方案**。选择初始时刻为惯性基准系（$i_{b0}$ 和 $i_{n0}$）。
   * 引入**分段滑行积分平滑算法**对特定力进行平滑投影，有效消除了高频周期性摇摆线加速度的影响，极大地提升了双矢量定姿在恶劣海况下的解算精度与稳定性。

3. **基于零速修正（ZUPT）的卡尔曼滤波精对准 (EKF)**
   * 粗对准完成后，利用 15 维状态卡尔曼滤波器（位置、速度、姿态、陀螺常值偏差、加速度计常值偏差）进行在线反馈估计。
   * 科学设计零速观测噪声标准差（$\sigma_{ZUPT}=0.05\text{ m/s}$），使系统既能吸收瞬时晃动速度噪声，又能在 600 秒内将方位角高精度收敛到理想真值。

---

## 📂 项目目录结构

```directory
SINS-Initial-Alignment/
├── data/
│   ├── ts_static.mat      # 静基座实测惯导数据 (400Hz)
│   └── ts_imo_rot.mat     # 摇摆基座实测惯导数据 (400Hz，前500s摇摆，后100s停晃)
├── docs/
│   └── 惯性导航实验指导书.pdf # 项目关联的理论与实验指导书
├── .gitignore             # 排除 IDE 缓存、__pycache__ 等冗余文件
├── requirements.txt       # Python 第三方依赖库列表
├── static_base_coarse_alignment.py # 静基座解析粗对准脚本
├── swaying_base_alignment.py # 摇摆基座粗对准 + 卡尔曼精对准一键运行脚本
└── README.md              # 项目主文档
```

---

## 📐 坐标系与数据定义说明

### 1. 坐标系定义
* **PSINS 原始数据坐标系**：`右-前-上` (RFU) 载体坐标系，`东-北-天` (ENU) 地理坐标系。
* **pyins 解算坐标系**：`前-右-下` (FRD) 载体坐标系，`北-东-地` (NED) 地理导航坐标系。
* **转换关系（FRD = [Y_RFU, X_RFU, -Z_RFU]）**：
  $$\begin{cases} x_{FRD} = y_{RFU} \\ y_{FRD} = x_{RFU} \\ z_{FRD} = -z_{RFU} \end{cases}$$

### 2. 数据源格式
项目使用的数据源为 `.mat` 格式，大小为 `(N, 6)` 的矩阵 `dd`，其中：
* `dd[:, 0:3]`：陀螺增量测量值（$\text{rad}$）。
* `dd[:, 3:6]`：加速度计增量测量值（$\text{m/s}$）。
* 采样频率 $f_s = 400.0 \text{ Hz}$，步长 $dt = 0.0025 \text{ s}$。

---

## 🚀 快速上手与运行

### 1. 安装环境依赖
我们推荐使用 Python 3.8+ 环境。在项目根目录下，终端运行以下命令一键安装依赖：
```bash
pip install -r requirements.txt
```

### 2. 运行静基座对准
运行以下脚本，对静止状态下的惯导进行双矢量粗对准解算：
```bash
python static_base_coarse_alignment.py
```
**预期输出**：
```text
--- 正在加载数据: data/ts_static.mat ---
双矢量解析粗对准结果: Roll=-2.2341°, Pitch=-4.3820°, Heading=-69.6981°
```

### 3. 运行摇摆基座“粗对准+精对准+可视化”
运行以下脚本，自动执行：**30s 凝固惯性系粗对准** $\rightarrow$ **初始姿态矩阵解析** $\rightarrow$ **600s 卡尔曼精对准** $\rightarrow$ **绘图可视化**：
```bash
python swaying_base_alignment.py
```
**预期输出**：
```text
--- 正在加载摇摆基座数据: data/ts_imo_rot.mat ---
正在计算 IMU 严密增量...
正在执行严密凝固惯性系双矢量定姿 (TRIAD)...
TRIAD 粗对准解析结果(t=0): Roll=-5.0660°, Pitch=-9.6413°, Heading=3.7082°

正在运行摇摆基座卡尔曼滤波精对准 (可能需要几秒钟)...

--- 摇摆对准最终结果 (KF平滑后) ---
Roll: 0.0022° | Pitch: 0.0418° | Heading: -0.0103°
```

---

## 📈 收敛结果与可视化展示

运行 `swaying_base_alignment.py` 后，Matplotlib 会自动弹窗生成对准收敛曲线图：

1. **Heading Convergence Under Swaying Base (航向角收敛图)**：
   * 初始粗对准航向误差较大（在 3.7° 附近），在 EKF 作用下，航向角在 $100\text{ s}$ 内迅速平滑收敛，最终稳定在 $-0.01^\circ$ 左右，展现了极佳的精度。
2. **Dynamic Roll and Pitch Tracking (水平摇摆动态追踪图)**：
   * 完美记录并解算出载体在波浪中前 $500\text{ s}$ 的动态摇摆规律以及 $500\text{ s}$ 后的停摆静止过程。

---

## 📖 理论算法细节

### 1. 凝固惯性系双矢量对准方程
我们在惯性系 $i_{b0}$ 和 $i_{n0}$ 中积分比力和重力：
$$v^{i_{b0}} = \int_0^T C_b^{i_{b0}}(t) f^b(t) dt$$
$$w^{i_{n0}} = \int_0^T C_n^{i_{n0}}(t) f^n(t) dt$$
通过前后分段滑行积分，得到两组不共线矢量，构造如下正交基：
$$r_1 = \frac{v_1}{\|v_1\|}, \quad r_2 = \frac{v_1 \times v_2}{\|v_1 \times v_2\|}, \quad r_3 = r_1 \times r_2$$
$$s_1 = \frac{w_1}{\|w_1\|}, \quad s_2 = \frac{w_1 \times w_2}{\|w_1 \times w_2\|}, \quad s_3 = s_1 \times s_2$$
求解的常值矩阵为：
$$C_{i_{b0}}^{i_{n0}} = [s_1, s_2, s_3][r_1, r_2, r_3]^T$$
在 $t=0$ 时，载体系与地理系分别与这两个惯性系重合，故初始姿态即为：
$$C_{b0}^{n0} = C_{i_{b0}}^{i_{n0}}$$

### 2. 卡尔曼滤波精对准状态转移与反馈
状态向量包含 15 个分量：
$$X = [\delta p^T, \delta v^T, \phi^T, \epsilon^T, \nabla^T]^T$$
通过高精度的 `pyins.filters.run_feedback_filter` 在线闭环修正平台误差角 and 传感器偏差，实现快速精对准。
