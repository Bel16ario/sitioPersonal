
---
title: "Research"
draft: false
description: "Research, completed and in-progress, by Luca Belaunzarán. Modelling and control of twisting morphing wings, two-phase distribution networks, and more."
---

## Modelling and Control of a Twisting Morphing Wing {#thesis}
<div style="display:flex; flex-wrap:wrap; gap: 2rem; align-items: flex-start;">
<div style="flex:1 1 320px;">

### Supervisor: Dr. Leonid Fridman

### 2026 - present

<kbd>Unsteady Lifting Line Theory</kbd> <kbd>Sliding Mode Control</kbd> <kbd>UASISI</kbd> <kbd>DUST</kbd> <kbd>C++</kbd>

I had the idea for my thesis while I was enrolled in the elective Aeroelasticity course in autumn 2024. I was then allowed to develop a research proposal as my final project in the Design Engineering course the next semester. At the recommendation of a former professor, I presented this proposal to Dr. Fridman, seeking a supervisor in the Control field. Dr. Fridman asked me to reformulate the problem statement into Control language. The next semester, during my stay at AGH University in Poland, I developed the first version of [UASISI](/projects/#uasisi) with the idea of using it to validate morphing wing controllers for my thesis. In April 2026, after coming back to Mexico, I rewrote my proposal from scratch, which culminated in a linearised state-space model. In May 2026, Dr. Fridman accepted this updated proposal and had me present it before his working seminar at the university. During the autumn semester, I generalised the aeroelastic derivation of my state-space model and showed that it could be reduced to models in the literature. In addition to this, I proposed model reductions both before and after aeroelastic and actuator couplings and implemented them in UASISI. The latest progress has been on the analysis of the models from a control perspective and current work revolves around designing the first controller and integrating DUST into UASISI for validation.

</div>
<img src="/images/research/thesis.webp" alt="Modelling and Control of Twisting Morphing Wings" style="flex:1 1 320px; max-width: 100%;">
</div>

---

## Distribution Network Solver for Two-Phase Flow in Pipes
<div style="display:flex; flex-wrap:wrap; gap: 2rem; align-items: flex-start;">
<div style="flex:1 1 320px;">

### Supervisor: Dr. José Enrique Guzmán Vázquez

### 2026 - present

<kbd>Mechanistic Approach</kbd> <kbd>Python</kbd> <kbd>BIFNESOL</kbd> <kbd>C++</kbd>

Mexican law requires 480 hours of social service as a prerequisite for graduation from any bachelor's degree. I sought to fulfil my social service through a research internship at a public institution that worked on technologies for the betterment of society. In March 2026, I ended up at UNAM's Institute of Engineering, in a department that works, amongst other things, with renewable energy technologies. At the institute, I am a research assistant to Dr. José Enrique Guzmán Vázquez, who tasked me with adapting Todini's GGA approach for solving water distribution networks to two-phase flows. I began by studying Taitel, Dukler and Xiao's mechanistic approach and writing Python software for regime map generation. I then worked on expressing the loss gradient models in each regime in a unified form that was similar to that used by Todini. Unifying the loss expressions allowed me to implement an integrator approach to predict the pressure profile and the regime transitions along a pipe. Currently, I am working on developing [BIFNESOL](/projects/#bifnesol) to facilitate the global solution of distribution networks.

</div>
<img src="/images/research/iingen.webp" alt="Distribution Network Solver for Two-Phase Flow in Pipes" style="flex: 1 1 320px; max-width:100%;">
</div>
