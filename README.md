# 分段长初级双边直线感应电机无位置传感器控制仿真

Position Sensorless Control Simulation for a Segmented Long Primary Double-Sided Linear Induction Motor (SLP-DSLIM)

本仓库提供分段长初级双边直线感应电机（SLP-DSLIM）的无位置传感器控制仿真。

## 文件说明

- `parameter.m`：电机参数及部分控制器参数。
- `LSTSMO.slx`：Simulink 仿真模型，需使用 MATLAB R2025a。

## 运行方法

1. 运行 `parameter.m`，将参数导入 MATLAB 工作区。
2. 打开并运行 `LSTSMO.slx`。

具体搭建方法与证明过程见以下论文：

> Y. Chen, K. Liao, W. Xu, Y. Jiang, Y. Tang and M. Zhang, "Vector Superposition Equivalent Model-Based Position Sensorless Control of Segmented Long Primary Double-Sided Linear Induction Motor," in *IEEE Transactions on Power Electronics*, vol. 41, no. 9, pp. 15014–15027, Sept. 2026, doi: [10.1109/TPEL.2026.3682438](https://doi.org/10.1109/TPEL.2026.3682438).

## 次级速度、位置与耦合系数的获取

仿真中在得到反电动势和次级磁链后，采用两种方式获取次级速度、次级位置和次级耦合系数：

1. 直接计算法
2. ESO-PLL

其中，ESO-PLL 属于后续工作，但因效果很好，已提前放入本仿真。

## 有传感器 / 无传感器切换

模型中有一个名为 `Signal` 的 Goto 模块，用于在有传感器控制与无传感器控制之间切换：

- `Signal = 0`：有传感器控制
- `Signal = 1`：无传感器控制

无传感器控制时存在切换速度，当前设置为 1 m/s，可根据实际情况调整。

## 注意事项与局限

当前仿真中的滑模增益不一定最优，后续也许可以利用 AI 进一步优化。

本方法目前只能在有限行程内保证无传感器控制的精度，因为误差会随次级运动距离而累积。工程上，长距离运行时通常在固定位置安装传感器，将绝对位置赋给无传感器控制，以实现位置校正。但这要求系统启动时次级的初始位置是已知的。

此外，该方法目前尚不支持减速工况，相关研究仍在进行。

---

This repository contains a simulation of position sensorless control for a segmented long primary double-sided linear induction motor (SLP-DSLIM).

## Files

- `parameter.m`: Motor parameters and selected controller parameters.
- `LSTSMO.slx`: Simulink model. MATLAB R2025a is required.

## How to Run

1. Run `parameter.m` to load the parameters into the MATLAB workspace.
2. Open and run `LSTSMO.slx`.

The modeling approach and proofs are presented in the following paper:

> Y. Chen, K. Liao, W. Xu, Y. Jiang, Y. Tang and M. Zhang, "Vector Superposition Equivalent Model-Based Position Sensorless Control of Segmented Long Primary Double-Sided Linear Induction Motor," in *IEEE Transactions on Power Electronics*, vol. 41, no. 9, pp. 15014–15027, Sept. 2026, doi: [10.1109/TPEL.2026.3682438](https://doi.org/10.1109/TPEL.2026.3682438).

## Estimation of Secondary Speed, Position, and Coupling Coefficient

After the back-EMF and the secondary flux are obtained in the simulation, the secondary speed, secondary position, and secondary coupling coefficient are obtained in two ways:

1. Direct calculation
2. An ESO-PLL

The ESO-PLL belongs to subsequent work. It is included in this simulation in advance because of its strong performance.

## Sensored / Sensorless Switching

A Goto block named `Signal` switches between sensored and sensorless control:

- `Signal = 0`: sensored control
- `Signal = 1`: sensorless control

In sensorless control, a transition speed is used. It is currently set to 1 m/s and can be adjusted as needed.

## Notes and Limitations

The sliding-mode gains in the current simulation are not necessarily optimal and may be further improved, for example with AI-based tuning.

The present method can only guarantee sensorless control accuracy over a limited travel range, because the error accumulates with the distance traveled by the secondary. In engineering practice, for long-distance operation, sensors are usually installed at fixed locations, and the absolute position is assigned to the sensorless controller for correction. This, however, requires the initial position of the secondary to be known when the system starts.

The method does not currently support deceleration. Related research is ongoing.
