---
layout: page
title: Research
---

# Motivation

My PhD project is about developing tools to _shape the performance of nonlinear control systems_. In the case of Linear and Time-Invariant (LTI) systems, characterizing stability is done in terms of poles/eigenvalues. Additionally, engineers have access to an intuitive description of the _performance_, or desired behavior, in terms of the frequency-domain. 

When systems are non-linear (NL), both the characterization of stability and the frequency-domain description of performance is lost. Most research on NL control systems focuses solely on _stability_, since this is often already hard enough. This leaves the aspect of _performance_ not even touched upon in most cases.

# My Work

The starting point of my work a set of tools that engineers use for LTI systems: the Bode and Nyquist diagram. Because of the unreasonable effectiveness of these tools in practice, my aim is to provide practical versions of these for NL systems. 

A modern tool I used a lot so far is the Scaled Relative Graph (SRG) [1], which can be seen as a generalization of the spectrum of an operator. Chaffey et al. [2] took notice of this development in monotone operator theory and applied it to the analysis of feedback systems. Recently, I also took up interest in the framework of Integral Quadratic Constraints (IQCs), which can sometimes be used as an alternative (and more established) computational route, as opposed to SRGs.

## Analysis of Unstable Systems

As pointed out in [2], the SRG has an intimate connection to the Nyquist diagram of a stable LTI system, and offers the same graphical interpretation of slope-restricted nonlinearities as the circle criterion. Our first work [3] shows how to apply SRG analysis to **unstable** LTI systems in the loop. A corollary of [3] is that SRG analysis fully reproduces the circle criterion, gives $L_2$-gain bounds, and generalizes the circle criterion by including dynamic nonlinearities.

The conference paper [3] is extended to a full journal paper in [4], where the analysis of unstable systems is extended beyond Lur'e systems. Moreover, in [4] we develop the mathematical connection between the Nyquist diagram and the SRG. Additionally, we show in [5] how the tools in [3] may be used to design reset/hybrid controllers for _unstable_ open-loop plants.

An alternative and more general way to study unstable systems using SRG-based methods is through the so-called _hard SRG_ [8]. In [9], we develop a method to exactly compute the hard SRG of real rational transfer matrices. We also prove that in the SISO case, the hard SRG is identical to the extended SRG from [3]. In [9], we also discuss the hard SRG as surrogate for MIMO Nyquist criteria, and show how it can be used for graphical controller tuning.

## Nonlinear Bode Diagrams and Frequency-Domain Analysis

Where [3],[4] extend the range of applicability of SRG stability analysis by leveraging the Nyquist stability criterion, our second work [6] aims to extend the Bode diagram to NL systems. We leverage the property that many nonlinear systems preserve the periodicity of the input to compute **frequency-dependent gain bounds**. By plotting these bounds as magnitudes as function of frequency, one obtains a _nonlinear Bode plot_. These NL Bode plots can be made for open-loop and closed-loop systems, which allows for the definition of the corresponding _bandwidths_ as well. 

In [10], we generalize the Bode diagram from [6] to **multivariable** systems which may include **multiple** nonlinear blocks. We also develop computational tools based on IQCs in [10], instead of SRGs in [6]. In [10], the proposed theory is demonstrated on an experimental setup as well, which closes the _theory-practice gap_ for the nonlinear Bode diagram as a control engineering tool!

## Multivariable Nonlinear Systems

From the control theory perspective, all works mentioned before [2-6] focus on systems with one input and one output. Extending the method to multivariable systems, also known as _Multiple-Input Multiple-Output_ (MIMO) systems, is not so hard in the square case, i.e. systems having the same amount of inputs as outputs. In the non-square case, however, it was not known how to do this at all. 

In our recent paper [7], we develop a complete and mathematically rigorous framework for non-approximative stability and $L_2$-gain analysis for multivariable nonlinear systems, which may be non-square. We develop both the incremental and non-incremental theory, where the former provides additional well-posedness guarantees. One can view [7] as a generalization of the internal stability, well-posedness and $H_\infty$-norm computations that form the cornerstone of modern robust control design. In this paper, we also show precisely what the benefits of non-square analysis are in the SRG context.


## References

[1] Ryu, Ernest K., Robert Hannah, and Wotao Yin. "Scaled relative graphs: Nonexpansive operators via 2D Euclidean geometry." _Mathematical Programming_ 194.1, pp. 569-619, 2022.

[2] Chaffey, Thomas, Fulvio Forni, and Rodolphe Sepulchre. "Scaled relative graphs for system analysisn," in _2021 60th IEEE Conference on Decision and Control (CDC),_ 2021.

[3] J. P. J. Krebbekx, R. Tóth, and A. Das, "Scaled Relative Graph Analysis of Lur'e Systems and the Generalized Circle Criterion," in _Proc. of the 2025 European Control Conference_, 2025. ([arXiv link](https://arxiv.org/abs/2411.18318)).

[4] J. P. J. Krebbekx, R. Tóth, and A. Das, "On the Nyquist Criterion and the Scaled Relative Graph for SISO systems: A Generalized Circle Criterion." arXiv preprint arXiv:2507.15564 ([arXiv link](https://arxiv.org/abs/2507.15564)), 2025 (updated 2026).

[5] J. P. J. Krebbekx, R. Tóth, and A. Das, "Reset Controller Analysis and Design for Unstable Linear Plants using Scaled Relative Graphs." arXiv preprint arXiv:2506.13518 ([arXiv link](https://arxiv.org/abs/2506.13518v2)), 2025.

[6] J. P. J. Krebbekx, R. Tóth, and A. Das, "Nonlinear Bandwidth and Bode Diagrams based on Scaled Relative Graphs," in _Proc. of the IEEE 64th IEEE Conference on Decision and Control,_ 2025. ([arXiv link](https://arxiv.org/abs/2504.01585)).

[7] J. P. J. Krebbekx, R. Tóth, and A. Das, "Analysis of Non-Square Nonlinear MIMO Systems using Scaled Relative Graphs." arXiv preprint arXiv:2507.16513 ([arXiv link](https://arxiv.org/abs/2507.16513)), 2025 (updated 2026).

[8] Chen, Chao, Sei Zhen Khong, and Rodolphe Sepulchre (2025). "Soft and Hard Scaled Relative Graphs for Nonlinear Feedback Stability."

[9] J. P. J. Krebbekx, E. Baron-Prada, R. Tóth, and A. Das, "Computing the Hard Scaled Relative Graph of Square LTI Systems."  in _Proc. of the IEEE 65th IEEE Conference on Decision and Control,_ 2026. ([arXiv link](https://arxiv.org/abs/2511.17297)).

[10] J. P. J. Krebbekx, R. Tóth, and A. Das, "Nonlinear Bode Diagrams for MIMO Systems via IQCs and the Generalized KYP Lemma." arXiv preprint arXiv:2611.39593 ([arXiv link](https://arxiv.org/abs/2611.39593)), 2026.