# MUP R20250924
*R20240813* [ [changelog] ](https://github.com/oravec-juraj/mup/wiki/changelog) [ [RMPC_BLOCK] ](https://github.com/oravec-juraj/mup/wiki/rmpc_block) [ [MUP and CLI] ](https://github.com/oravec-juraj/mup/wiki/cli) [ [SOFT-CON] ](https://github.com/oravec-juraj/mup/wiki/SOFT-CON)

*wiki20250924.1*

## MUP Description

MUP is a MATLAB/Simulink toolbox for online robust MPC design in the LMI framework. MUP toolbox represents an effective and user-friendly tool. Therefore, it is recommended to use the software for educational purposes. MUP is distributed in the hope that it will be useful, but without any warranty. Required dependencies are [YALMIP](http://users.isy.liu.se/johanl/yalmip/) and recommended solver is [SeDuMi](http://sedumi.ie.lehigh.edu/) or [Mosek](https://mosek.com/). They are not included in the toolbox.

If you use the MUP toolbox, we would be happy to hear about it. Please let us know at juraj.oravec@stuba.sk.

## MUP Citation

MUP toolbox has been presented at the American Control Conference, June 4-6 2014, in Portland, Oregon, USA:

[Bakošová, M. - Oravec, J.: Robust Model Predictive Control of a Laboratory Two-Tank System. In Proc. of the American Control Conference, Portland, Oregon, USA, pp. 5242-5247, 2014. ](http://www.scopus.com/record/display.url?eid=2-s2.0-84905674570&origin=resultslist&sort=plf-f&src=s&st1=Robust+model+predictive+control+of+a+laboratory+two-tank+system&sid=269F40DE7F67A99BC39839ABD67F27BE.53bsOu7mi7A1NSY7fPJf1g%3a290&sot=b&sdt=b&sl=78&s=TITLE-ABS-KEY%28Robust+model+predictive+control+of+a+laboratory+two-tank+system%29&relpos=0&relpos=0&citeCnt=1&searchTerm=TITLE-ABS-KEY%28Robust+model+predictive+control+of+a+laboratory+two-tank+system%29)

BibTeX entry for use in LATEX with \usepackage{url}:

>@inproceedings{mup,

>author = {Bako\v{s}ov\'a, M. and Oravec, J.},

>title = {Robust Model Predictive Control of Uncertain Linear Systems with Persistent Disturbances and Input Constraints},

>booktitle = {American Control Conference},

>year = {2014},

>pages = {5242--5247},

>address = {Portland, Oregon, USA},

>url = {https://github.com/oravec-juraj/mup/wiki/}

>}

## MUP Disclaimer

MUP toolbox is distributed under the GNU [General Public License (GPL)](http://www.gnu.org/licenses/gpl.html), but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. It is the user's responsibility to assess the correctness of the theory and software implementation before putting it to use in their own research or exploiting the results commercially. We are, however, very happy to answer any questions and investigate any bug reports. 

## MUP Localization

The software has recently been localized into the following languages:

* English

## MUP Compatibility

The toolbox has been created in the MATLAB/Simulink programming environment. It can be run in MATLAB 2014a - Simulink v8.3 and newer.

## MUP Installation

To install the toolbox in a successful way, go through the following seven steps:

1. Download the software package from the link: [download](https://github.com/oravec-juraj/mup/releases).
2. Unzip the package into the required home folder (e.g.: MATLAB/toolbox/mup).
3. Run MATLAB.
4. In the MATLAB menu, use File/Set Path...
5. Use the button [Add with Subfolders...].
6. Find out the chosen home folder.
7. Use the button [Save] to save the changes.

Alternatively, you can use [tbxmanager](http://www.tbxmanager.com/) to install MUP by typing:
```
tbxmanager install mup
```
and to update mup you can type:
```
tbxmanager update mup
```

To check the functionality of the MUP toolbox type:
```
muptest;
```
Then the output may look like the following:
```
 MUPTEST finished.
 RMPC design methods are available.
 List of available methods:
   1: Cao et al. (2005)
  ...
  19: Zhang et al. (2013)
 YALMIP found.
 SDP solver(s): MOSEK,SCS,SeDuMi.
 SOFT-CON module is available.
 No problems detected.
```

## Problem to solve:

The task is to find an optimal robustly stabilizing state-feedback control law. The control inputs are computed using the gain matrix of the state-feedback control law. This matrix is designed to solve the semidefinite programming (SDP) of the convex optimization problem. The problem is formulated using linear matrix inequalities (LMI). The infinity prediction horizon is considered. The controlled process is described using the linear state-space system with parametric uncertainties in the discrete-time domain given by:

x(t+Ts) = A x(t) + B u(t), x(0) = x0,
y(t) = C x(t),

[A,B,C] \in S, S = convhull([A(v),B(v),C(v)], \forall v \in {1,\ldots, Nv}),

where

* x(t) is Nx-dimensional real-valued vector of system states,
* u(t) is Nu-dimensional real-valued vector of system inputs,
* y(t) is Ny-dimensional real-valued vector of system outputs,
* x0   is Nx-dimensional real-valued vector of system initial conditions,
* A(v) is (Nx)-dimensional square matrix of system states,
* B(v) is (Nx)-times-(Nu)-dimensional matrix of system inputs,
* C(v) is (Ny)-times-(Nu)-dimensional matrix of system outputs,
* v    denotes the vertex-dependence of the uncertain system,
* Ts   is the sampling time,
* S is a family of the uncertain system determined by the convex hull of vertex systems.
 
Then the state-feedback control law is designed as follows:

u(t) = F(t) x(t)

where

* F(t) is (Nu)-times-(Nx)-dimensional gain matrix of robust MPC.

The aim of control is to ensure robust stability in the sense of Lyapunov and simultaneously minimize the quadratic cost function value:

J(0 -> N) = sum_(t=0)^(N) ( x(t)' Wx x(t) + u(t)' Wu u(t) )

where

* N         is the total time of control,
* J(0 -> N) is the cost function value on the time interval [0,N],
* Wx        is the positively-semidefinite Nx-dimensional real-valued square matrix,
* Wu        is the positively-definite Nu-dimensional real-valued square matrix.

A presentation about MUP Toolbox can be downloaded here [ [How2use_mup.pdf] ](www.uiam.sk/~oravec/mup/files/support/how2use_mup_r20160321.pdf).

## Implemented RMPC methods

MATLAB/Simulink RMPC_BLOCK enables the computation of online robust MPC control input for a given system state. The controller is designed based on the following robust MPC design approaches:

* [M. V. Kothare, V. Balakrishnan, M. Morari (1996): Robust Constrained Model Predictive Control Using Linear Matrix Inequalities. Automatica 32, 10, 1361-1379.](http://www.sciencedirect.com/science/article/pii/0005109896000635)
* [F. A. Cuzzola, J. C. Geromel, M. Morari (2002): An Improved Approach for Constrained Robust Model Predictive Control, Automatica 38, 7, 1183-1189.](http://www.sciencedirect.com/science/article/pii/S0005109802000122)
* [W. J. Mao (2003): Robust Stabilization of Uncertain Time-Varying Discrete Systems and Comments on "An Improved Approach for Constrained Robust Model Predictive Control". Automatica 39, 1109-1112.](http://www.sciencedirect.com/science/article/pii/S0005109803000694)
* [Z. Wan, M. V. Kothare (2003): Efficient Robust Constrained Model Predictive Control with a Time-Varying Terminal Constraint Set. System & Control Letters 48, 375-383.](http://www.sciencedirect.com/science/article/pii/S0167691102002918)
* [Y. Y. Cao, Z. Lin (2005): Min-max MPC Algorithm for LPV Systems Subject to Input Saturation. Control Theory and Applications, IEE Proceedings 153, 266-272.](http://www.scopus.com/record/display.url?eid=2-s2.0-18844365393&origin=resultslist&sort=plf-f&src=s&st1=10.1049%2fip-cta%3a20041314&sid=138488EF1D94436E57537248C13F548B.aqHV0EoE4xlIF3hgVWgA%3a400&sot=b&sdt=b&sl=28&s=DOI%2810.1049%2fip-cta%3a20041314%29&relpos=0&relpos=0&citeCnt=15&searchTerm=DOI%2810.1049%2Fip-cta%3A20041314%29)
* [B. C. Ding, Y. G. Xi, M. T. Cychowski, T. O'Mahoney (2007): Improving Off-line Approach to Robust MPC Based-on Nominal Performance Cost, Automatica, 43, 158-163.](http://www.sciencedirect.com/science/article/pii/S0005109806003219)
* [Z. Li, Y. Shi, D. Sun, L. Wang (2008): An Improved Constrained Robust Model Predictive Control Algorithm for Linear Systems with Polytopic Uncertainty. Proc. of the 2008 IEEE/ASME Int. Conf. on Advanced Intelligent Mechatronics, Xi'an, China, 1272-1277.](http://www.scopus.com/record/display.url?eid=2-s2.0-52449114467&origin=resultslist&sort=plf-f&src=s&st1=An+Improved+Constrained+Robust+Model+Predictive+Control+Algorithm+for+Linear+Systems+with+Polytopic+Uncertainty&sid=138488EF1D94436E57537248C13F548B.aqHV0EoE4xlIF3hgVWgA%3a560&sot=b&sdt=b&sl=118&s=TITLE%28An+Improved+Constrained+Robust+Model+Predictive+Control+Algorithm+for+Linear+Systems+with+Polytopic+Uncertainty%29&relpos=0&relpos=0&citeCnt=2&searchTerm=TITLE%28An+Improved+Constrained+Robust+Model+Predictive+Control+Algorithm+for+Linear+Systems+with+Polytopic+Uncertainty%29)
* [H. Huang, D. Li, Z. Lin, Y. Xi (2011): An Improved Robust Model Predictive Control Design in the Presence of Actuator Saturation. Automatica 47, 861-864.](http://www.sciencedirect.com/science/article/pii/S0005109811000604)
* [T. Shi, H. Su, J. Chu (2013): An Improved Model Predictive Control for Uncertain Systems With Input Constraints. Journal of Franklin Institute, 350, 2757-2768.](https://www.sciencedirect.com/science/article/pii/S0016003213002408)
* [L. Zhang, J. Wang, K. Li (2013): Min-Max MPC for LPV Systems Subject to Actuator Saturation by a Saturation-dependent Lyapunov Function. Proc. of the 32nd Chinese Control Conference, Xi'an, China, 4087-4092.](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=6640136)

There are five more alternative robust MPC design approaches:

* nominal-system-optimization and additional-control-input-saturation-based RMPC method (denoted by: NSO and ACIS),
* nominal-system-optimization and weighted-additional-control-input-saturation-based RMPC method (denoted by: NSO and WACIS),
* nominal-system-optimization and saturation-dependent-Lyapunov-function-based RMPC method (denoted by: NSO and SDLF),
* parameter-dependent-Lyapunov-function and additional-control-input-saturation-based RMPC method (denoted by: PDLF and ACIS),
* parameter-dependent-Lyapunov-function and weighted-additional-control-input-saturation-based RMPC method (denoted by: PDLF and WACIS),

and these approaches were published in the paper of BibTeX entry for use in LATEX with \usepackage{url}:

>@inproceedings{AltRMPC,

>author = {Oravec, J. and Bako\v{s}ov\'a, M.},

>title = {Alternative {LMI}-based Robust MPC Design Approaches},

>booktitle = {Proceedings of the 8th IFAC Symposium on Robust Control Design},

>year = {2015},

>pages = {179--184},

>number = {8},

>address = {Bratislava, Slovak Republic},

>url = {https://github.com/oravec-juraj/mup/wiki/}

>}


## RMPC_BLOCK
[ [RMPC_BLOCK] ](https://github.com/oravec-juraj/mup/wiki/rmpc_block)

We developed MATLAB/Simulink block RMPC_BLOCK, that enables the design of RMPC in an efficient and user-friendly way. It can be initialized by typing in COMMAND-WINDOW of the MATLAB R2021a (or later): 
```
mup_rmpcblock_init
```
To run RMPC_BLOCK in MATLAB R2019b, R2020a, R2020b: 
```
mup_rmpcblock_init_r2019b
```
To run RMPC_BLOCK in MATLAB 2019a and older (up to MATLAB R2014a):
```
mup_rmpcblock_init_r2014a
```
To demonstrate robust MPC design using our MATLAB/Simulink block type in MATLAB COMMAND-WINDOW:
```
mup_rmpcblock_demo
```
More information can be found on the wiki page [RMPC_BLOCK](https://github.com/oravec-juraj/mup/wiki/rmpc_block).

## RMPC Design using MATLAB CLI
[ [MUP and CLI] ](https://github.com/oravec-juraj/mup/wiki/cli)

MUP enables the design of RMPC also using MATLAB Command Line Interface (CLI). It enables the implementation of the RMPC design into the more complex control problems.
To demonstrate robust MPC design using MATLAB CLI, type in MATLAB COMMAND-WINDOW:
```
mup_rmpc_demo
```
More information can be found on the wiki page [MUP and CLI](https://github.com/oravec-juraj/mup/wiki/cli).

## SOFT-CON

MUP toolbox has the module to implement LMI-based soft constraints on control inputs and system outputs. More information can be found using [SOFT-CON module homepage](https://github.com/oravec-juraj/mup/wiki/SOFT-CON).

## Benchmarks

It is possible to implement the RMPC considering some benchmark uncertain systems:

* benchmark of the paper [Kothare et al. (1996)](http://www.sciencedirect.com/science/article/pii/0005109896000635): *benchmark_kothare*,
* benchmark of the paper [Cuzzola et al. (2002)](http://www.sciencedirect.com/science/article/pii/S0005109802000122): *benchmark_cuzzola*.

To load, e.g., a benchmark of *Kothare et al. (1996)* type:
```
benchmark_kothare % to load the benchmark system
mup_expand_rmpc_block_ws % to expand its variables
```