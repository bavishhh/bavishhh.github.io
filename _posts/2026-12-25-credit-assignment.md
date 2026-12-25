---
layout: post
title: Credit Assignment in LLM Post-Training
date: 2026-12-25 
tags: rl, llm
categories: notes
giscus_comments: true
related_posts: false
---

Suppose an LLM generated a 1000-token solution to a math problem, and the answer turned out to be incorrect due to a mistake at token 237. The reward is given only at the end of the sequence. How should we update the LLM? 

(a) Should we decrease the probability of generating all the 1000 tokens? 

(b) Should we decrease the probability of generating only token 237?

(c) What about tokens that represented correct reasoning before the mistake?

(d) What if the model made a mistake but corrected itself later on?

**Credit assignment is the problem of determining how much each individual decision contributed to the overall outcome.**


# Credit assignment in policy gradient algorithms

Consider the simplest policy gradient algorithm, REINFORCE. With a terminal reward of $$+1$$ for success and $$-1$$ for failure, each token in a successful trajectory gets a positive weight in the gradient estimate.

Actions that have no effect on the expected return (conditioned on the state) contribute zero to the policy gradient on average.

REINFORCE performs credit assignment statistically, by averaging over sampled trajectories. It never explicitly identifies which action caused success or failure in an individual trajectory. 


## Introducing critics

For an undiscounted terminal reward, the policy gradient can be written as

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\pi_\theta}\left[
  \sum_t \nabla_\theta \log \pi_\theta(a_t \mid s_t)\, Q^{\pi_\theta}(s_t, a_t)
\right].
$$

Here, $$Q^{\pi_\theta}(s_t, a_t) = \mathbb{E}_{\pi_\theta}[G_t \mid s_t, a_t]$$ is the expected return after taking action $$a_t$$ in state $$s_t$$ and following $$\pi_\theta$$ thereafter.

Instead of considering how much reward we received in one particular trajectory, we consider how much reward we expect to receive after taking this action. 

However, there is a problem: being in a better state can give a higher reward even for a relatively bad action compared to being in a bad state. To adjust for this, we subtract a baseline, which is equal to the expected reward from that state following the current policy. 

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\pi_\theta}\left[
  \sum_t \nabla_\theta \log \pi_\theta(a_t \mid s_t)\, A^{\pi_\theta}(s_t, a_t)
\right].
$$

The advantage is $$A^{\pi_\theta}(s_t, a_t) = Q^{\pi_\theta}(s_t, a_t) - V^{\pi_\theta}(s_t)$$.

If we have a perfectly trained critic, we can update probabilities for intermediate tokens even with only a terminal reward. 

Suppose the LLM reasons correctly at first and then makes a mistake. An early token can have a positive advantage if it increases the expected return, even when the final reward is $$-1$$.


## Handling critic errors

In practice, we do not have a perfect critic, and the LLM can exploit critic's inaccuracies. Moreover, the critic is trained along with the LLM, which can introduce instabilities. 

PPO often uses Generalized Advantage Estimation (GAE), which trades off between relying on the critic and the observed return. For a complete response of length $$T$$, let $$V$$ be the critic's estimate, with $$V(s_T) = 0$$ at the terminal state. The one-step TD error is

$$
\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t).
$$

GAE combines these errors across the remaining tokens.

$$
\hat{A}_t^{\mathrm{GAE}} = \sum_{\ell=0}^{T-t-1} (\gamma\lambda)^\ell \delta_{t+\ell}.
$$

When $$\lambda = 0$$, only the current TD error contributes. For an LLM with reward $$R$$ only at the end and $$\gamma = 1$$, the reward on each non-terminal transition is zero, so

$$
\hat{A}_t = \delta_t = V(s_{t+1}) - V(s_t).
$$

This is highly localized feedback, but sensitive to critic approximation errors.

When $$\lambda = 1$$, the intermediate value estimates cancel. With the same undiscounted terminal reward, the return $$G_t$$ equals $$R$$ for every token, so

$$
\hat{A}_t = G_t - V(s_t) = R - V(s_t).
$$

The critic still provides a per-token baseline, but the return no longer involves bootstrapping.

An intermediate value of $$\lambda$$ does something in between, trading off the advantages and disadvantages of both the extremes. 


## Getting rid of the critic

Critics require additional computation and memory. Typically, critic networks are of similar size as that of LLMs. We could have a shared backbone and have separate heads for the LLM and the critic, as typically done in classical RL, but this could result in interfering gradients. GRPO, therefore, gets rid of the critic and computes the advantage using a Monte Carlo estimate of the baseline.

For a given prompt $$x$$, sample $$G$$ responses and compute

$$
\hat{A}_i = \frac{R_i - \operatorname{mean}(R_1, \ldots, R_G)}
{\operatorname{std}(R_1, \ldots, R_G) + \epsilon}.
$$

Every token within response $$i$$ receives the same advantage $$\hat{A}_{i,t} = \hat{A}_i$$.

We therefore go back to statistical credit assignment as before. We can also look at GRPO's baseline as a Monte Carlo estimate of the value of the initial state (prompt).

$$
\hat{V}^{\pi_\theta}(x) = \frac{1}{G} \sum_{i=1}^{G} R_i.
$$

Therefore, instead of using a per-token critic as in PPO, GRPO just uses the prompt's critic value as the baseline for the entire trajectory. 

Unlike classical RL, LLMs make resetting back to a particular state convenient. GRPO exploits this by sampling multiple responses from the same prompt and estimating the value of the initial state (prompt).

However, credit assignment happens across trajectories within the group, and not within a single trajectory. If the model makes a mistake, corrects it eventually, and produces the only correct answer in its group, the mistake and the correction both get the same positive weight. To tell those two decisions apart within that response, we'd need the critic back or some way other to estimate how the chances of success changed along the way.


