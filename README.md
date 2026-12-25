EchoStateNetwork
================

C++ implementation of an Echo State network

## Model and interpretation

An ESN preserves a fixed, randomly initialised recurrent reservoir and trains a readout. A typical leaky update is $r_{k+1}=(1-\alpha)r_k+\alpha\tanh(Wr_k+W_{in}u_k)$, followed by a linear output. Ridge regularisation penalises large readout coefficients. The reservoir weights and washout period affect the representation and should be documented when comparing experiments.

The historical C++ source uses Eigen and an Xcode project. Work from the `ESN/` directory for the packaged Mackey–Glass input and configuration. Machine-specific absolute paths have been removed; the Mackey–Glass input fails explicitly on incomplete or invalid observations. The two output files are generated in the working directory; run the executable in a disposable working copy if preserving earlier results.

The existing implementation and data are retained, including the original attribution. No new comparative forecasting claim is made: this update could not compile the Eigen-dependent Xcode project in the available Linux environment. For an independent, modern numerical and evaluation demonstration, see the [related Lorenz learning project](https://github.com/AdamJamesSheppard/Echo-State-Networks-Nonlinear-Vector-Autoregression-and-Data-Assimilation-for-Chaotic-Systems).

## Mathematical textbook introduction

[Read the mathematical introduction (PDF)](docs/Textbook-Introduction.pdf) · [LaTeX source](docs/Textbook-Introduction.tex).

The companion develops the mathematical foundations, worked examples, figures, implementation changes and limitations.
