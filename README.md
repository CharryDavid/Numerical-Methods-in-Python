# Numerical Methods in Python

This repository contains a collection of Jupyter notebooks demonstrating various numerical methods implemented in Python. These notebooks are part of the tutorial works for the ISC3 course in Autumn 2024.

## Notebooks

The repository includes the following notebooks:

*   **`Least square methods.ipynb`**: Covers least-square polynomial approximation and regression by a piecewise linear function, including Tikhonov regularization.
*   **`Numerical schemes for differential problems_Odeint,ExplicitEuler,Rk2,Verlet,Semi Implicit.ipynb`**: Implements and compares several numerical schemes for solving differential equations, such as Explicit Euler, Runge-Kutta 2 (RK2), Verlet, and semi-implicit schemes, applied to the nonlinear Duffing oscillator.
*   **`Ordinary differential equations_CellGrowth_NonlinearDuffling_ExplicitEuler.ipynb`**: Introduces ordinary differential equations (ODEs) with examples of a cell growth model and the nonlinear Duffing oscillator, solved using `scipy.integrate.odeint` and the Explicit Euler method.
*   **`Polynomial Interpolation.ipynb`**: Explores polynomial interpolation using the Horner algorithm, divided differences, and demonstrates the Runge phenomenon with both uniform and Tchebychev points.
*   **`Solution of system of algebraic equations_fsolve_NewtonsMethod_Eigenvalues_Eigenvectors.ipynb`**: Demonstrates solving systems of algebraic equations using `scipy.optimize.fsolve` and Newton's method. It also includes an application for finding eigenvalues and eigenvectors of a matrix.

## Getting Started

To run these notebooks, you will need to have Python and Jupyter Notebook installed. The main libraries used in these notebooks are:

*   [NumPy](https://numpy.org/)
*   [SciPy](https://www.scipy.org/)
*   [Matplotlib](https://matplotlib.org/)

You can install these libraries using pip:

```bash
pip install numpy scipy matplotlib
```

After installing the dependencies, you can launch Jupyter Notebook and open the `.ipynb` files to explore the implementations and examples.

```bash
jupyter notebook
```
