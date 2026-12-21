---
layout: page
title: Spatial Gradient Distributions and Trainability in Variational Quantum Circuits
description: Theoretical and numerical investigation of spatial gradient distributions in variational quantum circuits, focusing on operator spreading, quantum-state structure, and coherent interference among Pauli contributions.
importance: 3
category: research
related_publications: false
---

**Independent Research · Variational Quantum Algorithms / Quantum Machine Learning**


## Research Motivation

Shallow quantum circuits and local cost functions are widely studied as strategies for mitigating barren plateaus in variational quantum algorithms (VQAs). However, these strategies introduce another challenge arising from the spatial locality of quantum circuits.

In shallow circuits with local connectivity, the backward causal light cone of each local cost observable is restricted by circuit depth. Even within this light cone, the region in which parameters receive meaningful gradient signals can be substantially smaller.

In hardware-efficient ansätze, I observed that gradient energy is highly concentrated near the support of the local cost observable, while distant parameters receive substantially weaker gradients.

This spatial imbalance can become problematic when degrees of freedom relevant to the optimization lie outside the effective range of these gradient signals. Although multiple local cost functions can collectively provide gradients across the circuit, avoiding barren plateaus does not necessarily guarantee that each cost function is sufficiently sensitive to the parameters relevant to the underlying problem.

Motivated by this limitation, I began investigating whether promoting operator spreading could extend the effective range of local gradient signals without substantially increasing circuit depth.

---


## Initial Hypothesis: Operator Spreading and Circuit Architecture

My initial hypothesis was that restricted operator propagation contributes to the spatial concentration of gradients in hardware-efficient ansätze.

In the Heisenberg picture, a cost observable is propagated backward through the circuit. The resulting operator structure determines which parameterized gates can potentially contribute to the gradient.

For example, consider a Z-type observable and a rotation around the Z axis:

$$ R_Z^\dagger(\theta) Z R_Z(\theta)=Z. $$

Since the rotation commutes with the observable, it does not generate additional Pauli components.

In contrast, a non-commuting rotation around the X axis gives

$$ R_X^\dagger(\theta) Z R_X(\theta) = \cos\theta\,Z+\sin\theta\,Y. $$

The newly generated Pauli components can spread through subsequent entangling gates. For example,

$$ CZ(Y\otimes I)CZ=Y\otimes Z, $$

whereas

$$ CZ(Z\otimes I)CZ=Z\otimes I. $$

These observations motivated me to investigate local non-commuting gate blocks designed to modify operator propagation and strengthen the gradients of parameters distant from the cost support.

---


## Local Non-Commuting Block Design

The baseline hardware-efficient ansatz consists of layers of single-qubit $$R_Y$$ and $$R_Z$$ rotations and nearest-neighbor $$CZ$$ gates. The local modification introduces an additional trainable two-qubit block after the $$CZ$$ chain of a selected layer.

For a bond $$(a,b)$$ in layer $$\ell$$, the implemented block is

$$ \begin{aligned} V_\ell^{(a,b)}={}& R_Y^{(a)}(\phi_{\ell,3})R_Y^{(b)}(\phi_{\ell,4})\\ &\times\mathrm{CNOT}_{a\to b}\\ &\times R_X^{(a)}(\phi_{\ell,1})R_X^{(b)}(\phi_{\ell,2}). \end{aligned} $$

The gates act from right to left, and the additional angles are independently initialized from a uniform distribution on $$[0,2\pi)$$.

For generic angles, this block mixes some Pauli strings outside the $$Z$$-diagonal sector $$\lbrace I,Z\rbrace ^{\otimes N}$$ preserved by the baseline $$R_Z$$ and $$CZ$$ gates. The resulting changes in Pauli composition can alter the spatial distribution of operator weight and the sensitivity of individual parameters. The term local non-commuting block refers to this sector mixing, rather than to non-commutation with the original cost observable itself.

I examined several spatial arrangements, including a central block, two off-center blocks (the binary layout), three blocks, and staggered placements across layers. I also investigated restricting the blocks to selected layers rather than inserting them throughout the circuit.


### Dynamical Lie Algebra

An important characteristic of the tested modifications is that they preserve the full dynamical Lie algebra of the baseline ansatz:

$$ \mathfrak g_{\mathrm{modified}} = \mathfrak g_{\mathrm{baseline}} =\mathfrak{su}(2^N), $$

up to physically irrelevant global phases. Thus, the modifications investigate changes in finite-depth operator propagation without restricting the dynamical Lie algebra, unlike approaches that deliberately impose symmetry constraints on the accessible dynamics.

However, equality of the dynamical Lie algebras does not imply equality of the sets of states reachable at a fixed circuit depth, nor does it guarantee improved trainability.

---


## Spatial Gradient Diagnostics

To distinguish spatial redistribution from actual gradient enhancement, I used complementary diagnostics that quantify both the magnitude and the spatial distribution of gradients.


### 1. Per-Qubit and Total Gradient Energy

Let $$g_\mu=\partial C/\partial\theta_\mu$$ denote the gradient of parameter $$\theta_\mu$$, and let $$q(\mu)$$ denote its associated qubit. The per-qubit gradient energy is

$$ G_q^2=\sum_{\mu:q(\mu)=q}g_\mu^2. $$

The total gradient energy is

$$ G_{\mathrm{tot}}^2=\sum_{q=1}^{N}G_q^2. $$

These quantities measure the absolute squared gradient magnitude associated with individual qubits and the entire circuit, respectively.


### 2. Center–Edge Gradient Bias

To compare regions containing different numbers of parameters, let $$S_i$$ denote the set of parameters associated with region $$i$$. Define the mean per-parameter gradient energy in that region as

$$ \bar\Delta_i(\boldsymbol\theta) = \frac{1}{|S_i|}\sum_{\mu\in S_i}g_\mu^2. $$

The spatial gradient bias between regions $$i$$ and $$j$$ is defined as

$$ B_{i\to j} = \log_{10}\left( \frac{\mathbb E[\bar\Delta_i]} {\mathbb E[\bar\Delta_j]} \right), $$

where the expectation is taken over independent initializations or independent optimization runs, and the logarithm is defined for positive regional means.

For a one-dimensional chain, I compare the two central qubits with the first and last two edge qubits. A positive center–edge bias indicates that the mean per-parameter gradient energy is greater at the center than at the edges, while zero indicates equality between the two regional means.

Importantly, a reduction in this relative measure can result from either enhanced edge gradients or suppressed central gradients. It therefore needs to be interpreted together with absolute gradient energies.


### 3. Gradient Entropy

For nonzero total gradient energy, define the normalized gradient energy on each qubit as

$$ f_q=\frac{G_q^2}{G_{\mathrm{tot}}^2}, \qquad \sum_q f_q=1. $$

The gradient entropy is

$$ H_{\mathrm{grad}}=-\sum_q f_q\log f_q, $$

with $$0\log 0=0$$. This entropy approaches its maximum of $$\log N$$ for a spatially uniform energy distribution and is smaller when gradients are concentrated on a few qubits.

Like the center–edge bias, gradient entropy characterizes the distribution of gradient energy rather than its absolute scale.


### 4. Comparative Evaluation Protocol

When additional block parameters $$\boldsymbol\phi$$ are introduced, I distinguish their gradients from those of the original brickwork parameters $$\boldsymbol\theta$$:

$$ G_q^2=G_{q,\theta}^2+G_{q,\phi}^2. $$

This separation prevents gradients associated with newly introduced parameters from being mistaken for enhanced gradients of the original circuit parameters.

I also compare circuit layouts at matched cost values during optimization, rather than relying solely on comparisons at the same iteration. This helps separate changes in gradient distribution from differences in optimization progress.

As a complementary diagnostic, I track the learning trajectories of individual bond observables, such as $$\langle Z_q Z_{q+1}\rangle$$, to examine how the local observables evolve across the circuit. For the studied window-local Ising cost, the bonds within the cost window approach their target values, while unconstrained edge bonds remain close to their initial values. This observation is specific to the objective used; it does not imply that the unconstrained bonds should converge to the same target.

---


## Numerical Investigation

I investigated several circuit layouts by inserting local non-commuting blocks at different spatial positions and circuit layers.

The numerical results revealed that reducing spatial gradient imbalance does not necessarily enhance the gradients of distant parameters.

For example, in a 14-qubit circuit with 30 layers, the binary layout reduced the center–edge gradient imbalance at initialization. However, a comparison of the absolute gradient energy of the shared brickwork parameters revealed the following:

| Gradient Energy | Baseline | Binary Layout |
| --- | ---: | ---: |
| Center | 100% | 50% |
| Edge | 100% | 82% |
| Total | 100% | 63% |

These results were obtained from exact state-vector gradients over 4,096 random initializations.

Although the gradient distribution became relatively more balanced, the absolute gradient energy of distant parameters decreased. The reduction in spatial imbalance therefore resulted from stronger suppression of central gradients rather than enhancement of distant gradients.


### Circuit Depth Dependence

Further experiments revealed that the effects of local circuit modifications depend strongly on circuit depth.

At shallow depths, certain off-center block layouts enhanced the gradient energy of distant parameters at initialization, although the absolute gains remained small.

At greater depths, however, this advantage diminished and could turn into a loss.

At the investigated training depth of $$L=2N+2$$, none of the twelve layouts screened at initialization or the seven layouts evaluated at matched cost provided robust enhancement of the edge gradients of the shared brickwork parameters.

These findings led me to investigate a more fundamental question:

**What determines the spatial distribution of gradients in variational quantum circuits, and why does enhanced operator spreading not necessarily lead to gradient enhancement?**

---


## Mathematical Framework


### 1. General Gradient Representation

Consider a parameterized quantum circuit $$U(\boldsymbol{\theta})$$ and a local cost observable $$O$$.

The cost function is defined as

$$ C(\boldsymbol{\theta}) = \langle 0^{\otimes N}| U^\dagger(\boldsymbol{\theta}) O U(\boldsymbol{\theta}) |0^{\otimes N}\rangle. $$

The gradient associated with an individual parameter $$\theta_\mu$$ is

$$ g_\mu(\boldsymbol{\theta}) = \frac{\partial C(\boldsymbol{\theta})} {\partial\theta_\mu}. $$

Separating the circuit at the corresponding parameterized gate gives

$$ U(\boldsymbol{\theta}) = U_{>\mu} e^{-i\theta_\mu A_\mu/2} U_{<\mu}, $$

where $$A_\mu$$ is the Hermitian generator of the gate and $$\theta_\mu$$ occurs only in that gate.

Defining the backward-propagated cost observable as

$$ O_{>\mu}=U_{>\mu}^\dagger O U_{>\mu}, $$

and the forward-propagated quantum state immediately after the parameterized gate as $$\rho_{\leq\mu}$$, differentiation of the cost function gives the exact identity

$$ g_\mu = \frac{i}{2} \mathrm{Tr} \left( \rho_{\leq\mu} [A_\mu,O_{>\mu}] \right). $$

This expression shows that an individual gradient depends on both the backward-propagated observable and the forward-propagated quantum state.

For a parameter outside the backward causal light cone of the observable,

$$ [A_\mu,O_{>\mu}]=0, $$

and therefore

$$ g_\mu=0. $$

However, even when the commutator is nonzero, its expectation value in the forward-propagated state can be small or vanish.

Consequently, operator spreading alone is insufficient to characterize individual gradient magnitudes.

---


### 2. Pauli Decomposition of Individual Gradients

To investigate this relationship more explicitly, I expanded the backward-propagated observable in the Pauli basis:

$$ O_{>\mu}=\sum_\alpha c_\alpha P_\alpha, $$

where

$$ P_\alpha\in\lbrace I,X,Y,Z\rbrace ^{\otimes N}. $$

Substituting this expansion into the gradient identity gives

$$ g_\mu = \frac{i}{2} \sum_\alpha c_\alpha \mathrm{Tr} \left( \rho_{\leq\mu}[A_\mu,P_\alpha] \right). $$

For a Pauli-generated gate, only Pauli components that anticommute with the gate generator can contribute to the gradient.

Defining

$$ \mathcal{A}_\mu = \lbrace \alpha:\lbrace A_\mu,P_\alpha\rbrace =0\rbrace , $$

and

$$ m_\alpha = \mathrm{Tr} \left( \rho_{\leq\mu}iA_\mu P_\alpha \right), $$

the gradient can be expressed as

$$ g_\mu = \sum_{\alpha\in\mathcal{A}_\mu} c_\alpha m_\alpha. $$

Here, $$c_\alpha$$ represents the coefficient of a backward-propagated Pauli component, while $$m_\alpha$$ represents the expectation value of the corresponding gradient observable in the forward-propagated state.

Squaring the gradient gives

$$ g_\mu^2=D_\mu+I_\mu, $$

where

$$ D_\mu = \sum_{\alpha\in\mathcal{A}_\mu} c_\alpha^2m_\alpha^2 $$

and

$$ I_\mu = 2\sum_{\substack{\alpha<\beta\\ \alpha,\beta\in\mathcal{A}_\mu}} c_\alpha c_\beta m_\alpha m_\beta. $$

The first term represents the incoherent contributions of individual Pauli components, while the second represents interference among those contributions.

This expression provides a common starting point for analyzing gradients at random initialization and during optimization.

---


## Gradient Analysis at Initialization


### Operator Reach and State Visibility

By applying established Pauli-path second-moment methods to individual parameters, I analyzed the spatial distribution of gradients at random initialization.

For the circuit architectures studied, consisting of independently initialized uniform-angle Pauli rotations and Clifford gates satisfying the relevant layer conditions, the cross terms vanish in the ensemble average:

$$ \mathbb E[I_\mu]=0. $$

Consequently,

$$ \mathbb E[g_\mu^2] = \mathbb E[D_\mu]. $$

For a Pauli cost observable $$O=aP_0$$, the gradient second moment admits an exact probabilistic representation:

$$ \boxed{ \mathbb E[g_\mu^2]=a^2R_\mu V_\mu } $$

where:

- **Operator reach ($$R_\mu$$):** the probability that a backward-propagated Pauli path anticommutes with the gate generator.
- **State visibility ($$V_\mu$$):** the conditional probability that the resulting Pauli path is visible to the input state, given that the anticommutation condition is satisfied.

For the computational-basis input state, this visibility condition corresponds to the Pauli path reaching the input as a string consisting only of identity and Z operators.

Importantly, reach and visibility are not assumed to be independent.

The resulting Pauli-path analysis was validated against exact state-vector gradient calculations at the individual-parameter level.


### Reach–Visibility Competition

The factorized expression provides an explanation for why enhanced operator spreading does not necessarily increase gradient magnitudes.

For the same cost observable, comparing a modified circuit with the baseline gives

$$ \frac{ \mathbb E[g_{\mu,\mathrm{modified}}^2] }{ \mathbb E[g_{\mu,\mathrm{baseline}}^2] } = \frac{R_{\mu,\mathrm{modified}}} {R_{\mu,\mathrm{baseline}}} \frac{V_{\mu,\mathrm{modified}}} {V_{\mu,\mathrm{baseline}}}. $$

Equivalently, when the relevant quantities are positive,

$$ \Delta\log\mathbb E[g_\mu^2] = \Delta\log R_\mu + \Delta\log V_\mu. $$

Gradient enhancement therefore requires the gain in operator reach to outweigh any accompanying loss of state visibility.

In the circuits studied, local non-commuting blocks can increase operator reach while simultaneously reducing state visibility.

The balance between these effects depends on circuit depth and block placement.

This accounts for the observed depth-dependent enhancement and suppression of distant gradients at initialization in the tested layouts.

---


## Global Cost Functions and Fundamental Limitations

The preceding analysis concerns how local circuit modifications change finite-depth gradient distributions. I also investigated whether these modifications could alter the exponential gradient suppression associated with global cost observables in the deep-circuit regime.


### Pauli-Path Stationary Distribution

Under the initialization and circuit conditions described above, the second moments of Pauli coefficients can be represented by a stochastic process on nonidentity Pauli strings. Its transition matrices are doubly stochastic, so the uniform distribution

$$ \pi^*(\alpha)=\frac{1}{4^N-1} $$

is stationary. For the layouts examined, the Pauli-path distribution converges to this stationary distribution as circuit depth increases at fixed $$N$$.

For the input state $$\lvert 0\rangle^{\otimes N}$$, a nonidentity Pauli string has a nonzero expectation value only if it consists entirely of $$I$$ and $$Z$$ operators. There are $$2^N-1$$ such strings among the $$4^N-1$$ nonidentity strings. Hence, at stationarity,

$$ \Pr_{\pi^*}(\mathsf Z_{\mathrm{in}}) =\frac{2^N-1}{4^N-1} =\frac{1}{2^N+1}. $$

For a traceless cost observable with squared Pauli norm

$$ a^2=2^{-N}\mathrm{Tr}(O^2), $$

the corresponding stationary cost variance is

$$ \mathrm{Var}(C)=\frac{a^2}{2^N+1}. $$

For parameters sufficiently far from both ends of a deep circuit, such that both circuit segments have mixed, the gradient second moment approaches the familiar deep-circuit scale

$$ \mathbb E[g_\mu^2]\simeq\frac{a^2}{2(2^N+1)}. $$

For a normalized Pauli cost, such as the global observable $$O=Z^{\otimes N}$$, this is exponentially small in the number of qubits.


### Implications for Circuit Modifications

The inserted blocks preserve the uniform stationary distribution and the full dynamical Lie algebra of the tested circuits. They can change the finite-depth Pauli populations and the approach to stationarity, but they do not remove the exponential suppression once the circuit has reached the mixed regime.

This explains the common deep-circuit plateau observed for the baseline and central-block circuits with a global cost observable. The result also clarifies the distinction between reshaping finite-depth spatial gradient distributions and mitigating the asymptotic barren plateau.

The stationary analysis concerns increasing depth at fixed system size. It does not establish a mixing-time bound uniform in $$N$$, or prove that circuits of depth $$L=2N+2$$ are in the stationary regime for all system sizes.

---


## Gradient Analysis During Optimization


### Three-Factor Gradient Decomposition

The statistical assumptions used at initialization do not generally remain valid during optimization.

As parameters are updated according to the cost function, correlations can develop among them. Consequently, the cross terms in the squared gradient are no longer guaranteed to vanish in expectation.

To analyze individual trained circuits, I returned to the exact expression

$$ g_\mu^2=D_\mu+I_\mu. $$

Defining the total backward Pauli weight associated with anticommuting components as

$$ W_\mu = \sum_{\alpha\in\mathcal{A}_\mu} c_\alpha^2, $$

the incoherent contribution can be expressed as

$$ D_\mu = W_\mu \sum_{\alpha\in\mathcal{A}_\mu} \frac{c_\alpha^2}{W_\mu}m_\alpha^2. $$

I further defined a coherent interference factor:

$$ \chi_\mu = \frac{g_\mu^2}{D_\mu} = 1+\frac{I_\mu}{D_\mu}. $$

For nonzero denominators, these definitions give the exact three-factor decomposition

$$ \boxed{ g_\mu^2 = W_\mu \frac{D_\mu}{W_\mu} \chi_\mu } $$

The three factors have distinct mathematical interpretations:

- **Backward operator weight ($$W_\mu$$):** the total squared coefficient weight of Pauli components that anticommute with the gate generator.

- **Incoherent state visibility ($$D_\mu/W_\mu$$):** the weighted mean of squared expectation values of the corresponding gradient observables in the forward-propagated state.

- **Coherent interference ($$\chi_\mu$$):** the net reinforcement or cancellation among individual Pauli contributions.

In particular,

$$ \begin{cases} 0\leq\chi_\mu<1 &\text{Destructive interference},\\ \chi_\mu=1 &\text{Zero net interference},\\ \chi_\mu>1 &\text{Constructive interference}. \end{cases} $$

This decomposition reveals that even when individual Pauli contributions are substantial, their coherent cancellation can result in a small total gradient.


### Spatially Uneven Gradient Cancellation

Using this decomposition, I investigated how the spatial distribution of gradients evolves during optimization.

At initialization, the observed spatial imbalance was predominantly associated with the backward operator weight.

During optimization, however, the increase in spatial gradient imbalance was predominantly associated with spatially uneven cancellation among Pauli contributions.

In the investigated baseline circuit, Pauli contributions increasingly canceled at distant parameters relative to parameters near the cost support.

These results indicate that the spatial structure of gradients during optimization cannot be fully characterized by operator-spreading statistics at initialization.

---


## Quantitative Analysis of Gradient Imbalance During Optimization

To quantify the relative contributions of the three factors, I extended the decomposition to regional gradient statistics. For region $$i$$, let $$\overline W_i$$, $$\overline D_i$$, and $$\overline{g^2}_i$$ denote the per-parameter averages of the corresponding quantities, further averaged over independent runs.

Where the relevant denominators are positive, define

$$ \overline V_i=\frac{\overline D_i}{\overline W_i}, \qquad \overline\chi_i=\frac{\overline{g^2}_i}{\overline D_i}. $$

Then

$$ \overline{g^2}_i=\overline W_i\,\overline V_i\,\overline\chi_i. $$

The center–edge gradient bias can therefore be decomposed additively as

$$ \begin{aligned} B_{\mathrm{center}\to\mathrm{edge}} ={}&\log_{10}\frac{\overline W_c}{\overline W_e}\\ &+\log_{10}\frac{\overline V_c}{\overline V_e}\\ &+\log_{10}\frac{\overline\chi_c}{\overline\chi_e}. \end{aligned} $$

Here, $$c$$ and $$e$$ denote the center and edge regions, respectively. The quantities $$\overline V_i$$ and $$\overline\chi_i$$ are ratios of aggregated quantities, not arithmetic means of the individual visibility or interference factors.

In a separate set of 16 paired Adam training runs for the 10-qubit baseline circuit, the measured decomposition was as follows:

| Contribution to Center–Edge Bias | Initialization | At Matched Cost ($$C\leq-0.9$$) |
| --- | ---: | ---: |
| Backward operator weight | 0.273 | 0.336 |
| Incoherent state visibility | 0.039 | 0.132 |
| Coherent interference | 0.027 | 0.287 |
| Total spatial gradient bias | 0.339 | 0.755 |

At initialization, the interference contribution vanishes in the exact ensemble average under the stated assumptions. The small nonzero value in the table reflects finite-sample estimation.

Based on these rounded values, approximately 62.5% of the observed increase in center–edge bias is associated with the interference contribution. The dominant source of the initial spatial imbalance is the backward weight, whereas the subsequent growth is predominantly associated with spatially uneven cancellation.

This is an attribution within the exact Pauli decomposition of the measured gradients, not a general dynamical theory of how cancellation develops during training.

---


## Key Findings

- **Absence of barren plateaus does not guarantee spatially distributed gradient signals.** Individual local cost observables can remain weakly sensitive to distant parameters even within their causal light cones.

- **Operator spreading alone is insufficient to characterize gradient magnitudes.** Gradient formation depends on both the backward-propagated observable and the forward-propagated quantum state.

- **Local circuit modifications exhibit a depth-dependent competition between operator reach and state visibility.** Increased operator reach can be offset by reduced state visibility.

- **Reduced spatial gradient imbalance does not necessarily indicate improved trainability.** A relatively uniform gradient distribution can result from suppressing strong gradients rather than enhancing weak gradients.

- **Finite-depth gradient redistribution and asymptotic barren-plateau mitigation are distinct objectives.** The tested modifications preserve the deep-circuit stationary distribution and cannot remove its exponential gradient suppression.

- **Coherent interference is important during optimization.** In the circuits studied, the growth of spatial gradient imbalance was predominantly associated with spatially uneven cancellation among Pauli contributions.

---


## Research Implications

This research began with an attempt to extend the effective range of local gradient signals through circuit modifications and developed into a broader mathematical investigation of individual gradient formation.

The results highlight the importance of jointly considering operator propagation, quantum-state structure, and coherent interference when analyzing the trainability of variational quantum circuits.

The analysis also provides spatially resolved diagnostics for distinguishing genuine gradient enhancement from apparent improvements in gradient balance.

My broader research goal is to develop trainable quantum algorithms by understanding how circuit architecture, cost-function structure, and optimization dynamics jointly determine parameter sensitivity under practical resource constraints.

---


## Research Topics

`Variational Quantum Algorithms` · `Quantum Machine Learning` · `Trainability` · `Barren Plateaus` · `Operator Spreading` · `Pauli-Path Analysis` · `Gradient Interference` · `Optimization Dynamics` · `Hardware-Efficient Ansatz` · `Dynamical Lie Algebra`
