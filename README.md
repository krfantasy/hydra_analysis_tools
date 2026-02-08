**WORK IN PROGRESS**

## What
This repository provides several tools for analyzing code snippets from the Hydra video synthesizer.

Typical Hydra snippet rely heavily on feedback and cross-modulation between the four built-in framebuffers (o0...o3). This results in either a chaotic system or a recurrent dynamical system.

A fundamental question is: Does this snippet repeat? And if so, what is the period?

This project aims to answer that question by utilizing both static and runtime analysis of a given Hydra snippet.
