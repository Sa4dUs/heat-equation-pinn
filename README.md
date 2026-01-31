# Physics-Informed Neural Network for Heat Equation Solving

This project implements a Physics-Informed Neural Network (PINN) to solve the 2D heat equation, demonstrating how deep learning can be used to model thermal diffusion without traditional mesh-based datasets.

## Problem Description

The objective is to simulate how heat diffuses across a square plate over time. The system is governed by the heat equation, which relates the temporal change in temperature to its spatial distribution.

### Mathematical Formulation

The evolution of temperature $u(t, x, y)$ is defined by the following PDE:

$$\frac{\partial u}{\partial t} = \alpha \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right)$$

To make the problem well-defined, we establish the following initial and boundary conditions:

$$
\begin{cases}
    u(0, x, y) = 0 & \text{(Initial State: Cold plate)} \\
    u(t, 0, y) = u(t, x_{max}, y) = u(t, x, 0) = 0 & \text{(Boundary: Cold edges)} \\
    u(t, x, y_{max}) = 1 & \text{(Boundary: Heated top edge)}
\end{cases}
$$

In this setup, the top edge remains at a constant high temperature while the other edges are kept cold. The goal is to predict the temperature field as heat propagates through the domain.

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute the code for educational and commercial purposes.

## References

- Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2019). Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. Journal of Computational Physics, 378, 686-707. https://doi.org/10.1016/j.jcp.2018.10.045

- Cai, S., Wang, Z., Wang, S., Perdikaris, P., and Karniadakis, G. E. (April 21, 2021). Physics-Informed Neural Networks for Heat Transfer Problems. ASME. J. Heat Transfer. June 2021; 143(6): 060801. https://doi.org/10.1115/1.4050542

- PyTorch Contributors. (2024). Build the Neural Network: PyTorch Tutorials. Recuperado de https://pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html

- Foobot Tech Blog. (2023). Solving the Heat Equation with Physics-Informed Neural Networks (PINNs). Recuperado de https://techblog.foobot.io/ai/deeplearning/physics/pinns-heat-equation.html
