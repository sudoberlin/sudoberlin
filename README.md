# Shubham Singh

**Robot learning · World models · Reinforcement learning**

I study how a robot can learn from predicting what its own actions will do. Right now that means testing how reliably vision-language-action policies follow language. Next I want to build world models that predict an action's outcome and use reinforcement learning to improve from them. The longer goal is to build robot systems end to end, from perception and learning through to control.

## Research

**[Instruction-phrasing brittleness in vision-language-action models](https://github.com/sudoberlin/vla-phrasing-brittleness)** (independent study, ongoing)

Does a robot policy act the same way when one request is worded differently? I hold the scene, camera and robot state fixed and change only the instruction given to OpenVLA, so any change in behaviour can be traced to language. The first harness was built on SimplerEnv and the study is moving to LIBERO tasks in MuJoCo. The paraphrase sets and metrics are public.

**[BetaOthello](https://github.com/sudoberlin/BetaOthello)**

A reinforcement learning agent for Othello whose value function is a Bayesian neural network, trained from self-play with variational inference and compared against a standard DQN. Built with Narendra Gangwani at UT Dallas.

**[Image inpainting with deep learning](https://github.com/sudoberlin/image-inpainting)**

Three approaches to filling in missing regions of face images on CelebA: a coarse-to-fine network with contextual attention, a context encoder, and a GAN baseline. Built with Jiazheng Liu and Marin Budic at UT Dallas.

## Publication

**From Detection to Action: Closing the Response Gap with AI-Driven XDR Simulation.** Accepted at ITNG 2027 (Springer), with co-authors.

## Interests

World models and model-based reinforcement learning, vision-language-action policies, manipulation, uncertainty in learned control, and the kinematics and control side of robotics.

## Background

M.S. in Computer Science from UT Dallas and B.Tech in Electronics and Communication Engineering from NIT Nagaland.

I work as a software engineer on machine learning systems at Singular Analysts in Dallas. Before that I ported a production computer vision library from Java to C++ for wafer inspection at KLA, and built and deployed machine learning models at PNC.

Python, C++, PyTorch, MuJoCo.
