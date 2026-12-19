---
layout: post
title: Laplacian Representations in RL (Part 1)
date: 2026-12-19 
tags: rl
categories: notes
giscus_comments: false
related_posts: false
---


An intelligent agent needs to represent its knowledge in some form. In supervised learning, the features relevant for predicting labels y from inputs x are learnt by the model, typically end-to-end. In reinforcement learning, we have additional structure: the dynamics of the environment. An agent interacting with its environment needs to encode its knowledge about the dynamics  so that it can make decisions to collect more rewards. The question then is how an agent can represent the structure induced by the dynamics of its environment. Laplacian representations are one way to do so.


# What is a Laplacian? 

In general, the Laplacian describes the infinitesimal difference between the value of a function and its local neighbourhood. Mathematically, it is the divergence of the gradient of a scalar field, defined as

$$
\Delta f = \nabla\cdot\nabla f = \sum_{i=1}^n \frac{\partial^2 f}{\partial x_i^2}
$$

![Laplacian illustration]({{ '/assets/img/blog-laprep-part1-laplacian.png' | relative_url }}){: .img-fluid style="width: 100%; height: auto;"}

Consider the heat equation,

$$
\frac{\partial f(x, t)}{\partial t} = \kappa\Delta f
$$

Here, $f(x, t)$ is any scalar field (or temperature in the context of heat equation) and $\kappa$ is a constant. The differential equation describes how the temperature at a point changes depending on its temperature relative to its surroundings. If a region is hotter than its surroundings, its temperature tends to decrease, and if it is colder, its temperature tends to increase. Over time, this process causes the temperature distribution to become smoother.

Now consider the eigendecomposition of this operator:

$$
-\Delta u = \lambda u
$$

Here, $u$ is the eigenfunction and $\lambda$ is its corresponding eigenvalue. In other words, $u$ represents all functions that result in just a constant scaling when acted upon by the Laplacian operator. Now, suppose that we write the initial field (temperature) distribution in terms of eigenfunctions, i.e.,

$$
f(x, 0) = \sum_i c_iu_i(x)
$$

Then the solution to the heat equation becomes

$$
f(x, t) = \sum_i c_ie^{-\kappa\lambda_it}u_i(x)
$$

The way to interpret this is that the eigenvectors of the Laplacian operator are the different modes of diffusion and the eigenvalues denote how much they dissipate over time. Lower eigenvalue modes decay slowly, and therefore last longer, and higher eigenvalue ones decay quickly. 


## Graph Laplacians

The above equations are for fields over continuous spaces. What if we want to compute Laplacian over arbitrary structures, particularly, graphs? 

The second derivative of any function in one dimension can be written as

$$
f''(x) = \lim_{h\rightarrow 0} \frac{f(x+h) - 2f(x) + f(x-h)}{h^2}
$$

Note that the numerator is the sum of difference in values from both sides:

$$
(f(x+h) - f(x)) + (f(x-h) - f(x))
$$

We can extend this to graphs by summing up the difference over all the neighbouring nodes:

$$
(Lf)(i) = \sum_jA_{ij}(f(i) - f(j))
$$

where $A_{ij}$ is the edge weight. We can write this in matrix notation as

$$
L = D-A
$$

where A is the adjacency matrix and D is the degree matrix ($D_{ii} = \Sigma_jA_{ij}$).


## Random walks on graphs

Consider doing a random walk on a graph, i.e., at each node we transition to a neighbouring node with probability proportional to the edge weight. The corresponding transition matrix is

$$
P = D^{-1}A
$$

The entry $P_{ij}$ denotes the probability of transitioning from node i to j. This leads to the random-walk Laplacian:

$$
L_{rw} = D^{-1}L = I - P
$$

which implies

$$
(L_{rw}f)(i) = f(i) - \mathbb{E}_{j\sim P(\cdot|i)}[f(j)]
$$

Therefore, the random-walk Laplacian measures the difference between the value of a function at the current node and its expected value after taking a step in the random walk. 


# Laplacian Representations in RL

In RL, we model the problem of agent interacting with its environment using Markov Decision Process (MDP), which is a mathematical object $\langle \mathcal{S}, \mathcal{A}, \mathcal{P}, \mathcal{R}, \gamma \rangle$, where $\mathcal{S}$ is the state space, $\mathcal{A}$ is the action space, $\mathcal{P}$ is the transition kernel, $\mathcal{R}$ is the reward function and $\mathcal{\gamma}$ is the discount factor. 

For a given policy $\pi : \mathcal{S} \rightarrow \mathcal{P}(\mathcal{A})$, we can construct a graph by choosing the states to be nodes and connecting the node (i, j) with an edge of weight $P^\pi(i, j) = \sum_a\pi(a\mid i)\mathcal{P}(j\mid i, a)$. 

Similar to how heat diffuses over a physical space, the probability distribution of the agent's state diffuses over the state space as the agent interacts with the environment

$$
p_t^T = p_0^T(P^\pi)^t
$$

The corresponding random-walk Laplacian is

$$
L^\pi = I - P^\pi
$$

This brings us back to the eigenvectors discussed above. For an environment with reversible dynamics under the given policy, we can obtain an orthonormal basis of eigenvectors. 


## State representations using Laplacian eigenvectors

Consider the Laplacian eigensystem $L^\pi u_i = \lambda_i u_i$. For discrete state spaces, note that the dimension of the eigenvector is equal to the dimension of the state space, i.e., $u_i \in \mathbb{R}^{\lvert\mathcal{S}\rvert}$. 

Each eigenvector assigns a particular value to each state. We can use this to construct state representations. For each state, its representations becomes the vector of values assigned by different eigenvectors for that state. Typically, we choose the first few eigenvectors to construct Laplacian representation. Moreover, for a connected graph, the first eigenvector ($u_0$) is constant for all states, so we do not include that.

$$
\phi(s) = [u_1(s), u_2(s), ..., u_d(s)]^T
$$

For an eigenvector normalized under the stationary distribution, $L^\pi u_i = \lambda_i u_i$. Taking inner product with $u_i$, where the inner product is defined w.r.t. to the stationary distribution, we get,

$$
\lambda_i = \langle u_i, L^\pi u_i\rangle_{\rho^\pi}= \frac1{2}\mathbb{E}_{s\sim\rho^\pi, s'\sim P^\pi(\cdot | s)}[(u_i(s) - u_i(s'))^2]
$$

This shows that the eigenvectors with lower eigenvalues vary slowly over the state space compared to that of higher eigenvalues, just as in the heat diffusion equation. 

Laplacian representations therefore have a hierarchical structure: the initial coordinates of the representation vary slowly over the state space, capturing long-range information, whereas the later coordinates have more variation along the neighbouring states, capturing fine-grain  information. This fact makes it a useful representation for learning abstractions of the environment. 

