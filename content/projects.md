---
title: "Projects"
draft: false
description: "Projects by Luca Belaunzarán: UASISI simulation framework, inverse lift mapping with REINFORCE, BIFNESOL, and more."
---

## UASISI
<div style="display:flex; flex-wrap:wrap; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2025–Present

<kbd>C++</kbd> <kbd>pybind11</kbd> <kbd>CMake</kbd> <kbd>Python</kbd> <kbd>HDF5</kbd>

UASISI is an extensible and modular simulation framework written in C++. It is optimised for problems related to wings. I undertook this project when I realised the difficulty involved in coupling Simulink with external software, which was necessary for my thesis. For work relating to my thesis, I wanted to be able to integrate both PyTorch's machine learning capabilities and OpenFOAM simulations. I decided to port my simulation to a new framework that I developed from scratch. UASISI, like Simulink, is signal-based. Modules are implemented in separate C++ source files with separate dependencies. I have written over a dozen modules so far, including a Python wrapper and several steady and unsteady lifting line theory (LLT) solver implementations. I am currently working on a DUST wrapper and a preCICE interface for OpenFOAM ahead of a large refactor after my thesis defence. My hope for this project is that it will end up being useful to people other than myself.

[GitHub](https://github.com/Bel16ario/uasisi)

</div>
<img src="/images/projects/uasisi.webp" alt="UASISI" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>

---

## BIFNESOL
<div style="display:flex; flex-wrap:wrap; flex-direction:row-reverse; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2026–Present

<kbd>C++</kbd> <kbd>Eigen</kbd> <kbd>pybind11</kbd> <kbd>CMake</kbd>

BIFNESOL is a solver-agnostic fluid distribution network simulation framework. It provides a standardised topology definition format and a unified interface for solvers to access and output data. It is written in C++ and uses header-only libraries in its core to increase portability. The framework is currently in development as part of my research internship at UNAM's Institute of Engineering on the flow in distribution networks containing two-phase mixtures. The base libraries have been completed and a first version including a graphical interface and editor using Qt is planned for January 2027.

The repo for this project is currently private.

</div>
<img src="/images/projects/bifnesol.webp" alt="BIFNESOL" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>

---

## Inverse Lift Mapping with REINFORCE
<div style="display:flex; flex-wrap:wrap; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2026

<kbd>Reinforcement Learning</kbd> <kbd>UASISI</kbd> <kbd>PyTorch</kbd> <kbd>Python</kbd>

While on exchange at AGH, I enrolled in the Individual Research Project Related to Mechatronic Design course. However, I spent most of my free time during this semester developing the UASISI simulation framework. When it came time to put a project together, I decided to use my newly developed framework and I set out to find a solution to map lift distribution to wing torsion. Using UASISI's Python wrapper module along with PyTorch, I implemented a reinforcement learning scenario using a convolutional neural network as the agent. The code was included in UASISI's GitHub repo as an example.

It must be noted that, using a steady LLT approach, there is an exact solution to this problem. The natural continuation for this project would then be physics-informed reinforcement learning that leans on the exact steady solution to model an unsteady case.

[Code](https://github.com/Bel16ario/uasisi/tree/main/examples/reinforcementLearning) · [Report](/docs/reinforce.pdf)

</div>
<img src="/images/projects/reinforce.webp" alt="REINFORCE" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>

---

## Bare Metal Oscilloscope
<div style="display:flex; flex-wrap:wrap; flex-direction:row-reverse; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2024

<kbd>C</kbd> <kbd>ARM Cortex-M4</kbd> <kbd>Custom HAL</kbd> <kbd>ST7796s</kbd>

For my final project in my Microcontrollers and Microprocessors course, I developed a digital audio oscilloscope using a Texas Instruments Tiva C TM4C1294 microcontroller. The project was coded in C and the Hardware Abstraction Layer (HAL) was written from scratch in TI's CCS IDE. A TFT display with a Sitronix ST7796s driver was used to display the audio signal. This course in general taught me not only to program in assembly and low-level C, but also to effectively comb through very long datasheets.

[Code](https://github.com/Bel16ario/audioOsc)

</div>
<img src="/images/projects/oscilloscope.webp" alt="Oscilloscope" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>

---

## Panel Method Solver
<div style="display:flex; flex-wrap:wrap; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2024

<kbd>Go</kbd> <kbd>gnuplot</kbd>

The final project in my Aerodynamics course was originally meant to be a potential flow simulator. Due to the complexity and the short amount of time left, the project was changed to simply simulate flow over an airfoil using a pre-existing solver. I decided to write a simulator myself regardless and I used the Panel Method to do so. The program is coded in Go and it takes data files with airfoil coordinates, as well as flow parameters through arguments.

[Code](https://github.com/Bel16ario/panelsolver)

</div>
<img src="/images/projects/panel.webp" alt="Panel Method" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>

---

## PCPuma
<div style="display:flex; flex-wrap:wrap; flex-direction:row-reverse; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2022–2023

Due to a student strike in autumn 2022, an oversight committee comprising students, faculty administrators and university technical staff was created to improve wireless connectivity. In early 2023, I became a student representative and subsequently, student coordinator in the connectivity committee. We oversaw the installation of around 30 wireless access points to the existing network and the deployment of a new network, PCPuma. I proposed an initiative to include students in PCPuma's roll-out. More than 650 students across all 14 engineering bachelor's programmes signed up. A partnership with Cisco was established to provide training and issue technical diplomas to the participating students. Those who successfully passed training were then put into work brigades which ended up configuring the network's switches, writing testing scripts and measuring network performance across faculty grounds. In total, about 100 students participated and received certificates from the faculty.

[Newsletter 1](https://www.comunicacionfi.unam.mx/mostrar_nota.php?id_noticia=2669) · [Newsletter 2](https://www.comunicacionfi.unam.mx/mostrar_nota.php?id_noticia=2826)

</div>
<img src="/images/projects/pcpuma.webp" alt="PCPuma" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>

---

## Line Follower
<div style="display:flex; flex-wrap:wrap; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2023

<kbd>C</kbd> <kbd>Arduino</kbd> <kbd>ESP32</kbd> <kbd>3D Printing</kbd>

This line follower was built for the recruitment process into my faculty's robotics club. The frame was 3D printed and held together with copper inserts and metric screws. A maximum of two reflectivity sensors were allowed. An ESP32 microcontroller programmed with Arduino was used alongside two Pololu motors. It was the only line follower that managed to follow the line smoothly.

[Code](https://github.com/Bel16ario/lineFollower) · [Video](/docs/follower.mp4)

</div>
<img src="/images/projects/follower.webp" alt="Line Follower" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>

---

## Cramer's Solver
<div style="display:flex; flex-wrap:wrap; flex-direction:row-reverse; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2022

<kbd>C</kbd>

This was the final project for my Introduction to Programming course. I developed a program written in C that can solve a linear system of equations of an arbitrary size. Importantly, this was my first approach to manual memory management and dynamic memory allocation, which were not part of the course. Matrix cofactors are calculated recursively.

[Code](https://github.com/Bel16ario/cramerSolver)

</div>
<img src="/images/projects/matrix.webp" alt="Matrix Solver" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>

---

## Consejo Table
<div style="display:flex; flex-wrap:wrap; gap:2rem; align-items:flex-start;">
<div style="flex:1 1 320px;">

### 2019

<kbd>Inventor</kbd> <kbd>Photoshop</kbd> <kbd>Illustrator</kbd> <kbd>Design</kbd>

This was the course project for my Design and Visual Communication (DVC) class during my senior year at Green Bay High School. Biomimicry was a central requirement in the course and during the first part of the academic year, I compiled photographs of nature during field visits. Particularly, I photographed leaves at the Domain Wintergardens. Through a few ideation stages, and with the influence of conic curves as well as constant client and stakeholder feedback, I landed on a steel, glass and MDF table design. Significant graphic material was rendered using Autodesk Inventor.

[Report](/docs/consejo.pdf) · [Poster](/docs/consejoPoster.jpg) · [Booklet](/docs/consejoBooklet.pdf) · [Cover](/docs/consejoCover.jpg)

</div>
<img src="/images/projects/consejo.webp" alt="Consejo Table" style="flex:1 1 320px; max-width:100%; border-radius:1px;">
</div>
