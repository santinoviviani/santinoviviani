<div align="center">

# Santino Viviani

**Data Analysis · Machine Learning · Physics Simulations · Lab Electronics**

Advanced Physics student at the University of Buenos Aires · Electromechanical Technician

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/santino-viviani-33233a379/)
[![Email](https://img.shields.io/badge/santinoviviani17%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:santinoviviani17@gmail.com)
![Buenos Aires](https://img.shields.io/badge/Buenos%20Aires%2C%20Argentina-555555?style=flat&logo=googlemaps&logoColor=white)
![Open to work](https://img.shields.io/badge/Open%20to%20work-2EA043?style=flat)

</div>

<br>

## Predicting a Formula 1 race before qualifying

**[f1-las-vegas-2026-prediction](https://github.com/santinoviviani/f1-las-vegas-2026-prediction)** · team project with Lucas Virzi and Franco Villegas

Days before the 2026 Las Vegas Grand Prix we predicted the starting grid, the places gained on lap 1, the chance of a safety car and the finishing order, using public data from 2021 to 2026 (Jolpica and OpenF1 APIs). Every model had to beat a simple baseline with a bootstrap confidence interval; when one didn't, we said so. After the race, I compared the prediction with what actually happened.

<p align="center"><img src="https://github.com/santinoviviani/f1-las-vegas-2026-prediction/raw/main/figures/prediction_vs_race_en.png" width="75%"></p>

| Grid vs. real qualifying | Pole position | Finishing order error | Drivers inside their 80% range |
|:---:|:---:|:---:|:---:|
| 2.7 places per driver | ✓ predicted correctly | 4.2 places (using the real grid: 5.0) | 15 of 22 |

Both errors are mean absolute errors: for each driver, the difference between predicted and actual position, averaged over the 22 drivers.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat) ![APIs](https://img.shields.io/badge/REST%20APIs-555555?style=flat)

<br>

## Fluid dynamics simulations and physics-informed neural networks

**[fluid-dynamics-simulations](https://github.com/santinoviviani/fluid-dynamics-simulations)** · coursework with Candela Gallo and Francisco Maresca

Particle paths in flows that change in time (Runge–Kutta 4), a neural network that learns a trajectory while obeying the equations of motion (PINN, PyTorch), and spectral solvers for three nonlinear wave equations. Every solver is checked against exact solutions with automated tests.

<p align="center">
<img src="https://github.com/santinoviviani/fluid-dynamics-simulations/raw/main/figures/lineas_de_corriente_ii.gif" height="200">
<img src="https://github.com/santinoviviani/fluid-dynamics-simulations/raw/main/figures/burgers_no_viscoso.gif" height="200">
<img src="https://github.com/santinoviviani/fluid-dynamics-simulations/raw/main/figures/kdv_dos_solitones.gif" height="200">
</p>

| Soliton after 20 units of travel | Two-soliton phase shifts | Burgers energy balance | KdV energy |
|:---:|:---:|:---:|:---:|
| error ≈ 10⁻⁹ | reproduced to 3 significant figures | residual 10⁻⁷ | conserved to 10⁻¹² |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

<br>

## Experimental physics

Three lab projects at UBA. In each one we built the setup and measured, and later I re-analysed the data and wrote a model in Python to compare it with.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/santinoviviani/leidenfrost-liquid-nitrogen"><img src="https://github.com/santinoviviani/leidenfrost-liquid-nitrogen/raw/main/figures/measured_boiling_curves.png"></a>
<br><b><a href="https://github.com/santinoviviani/leidenfrost-liquid-nitrogen">Leidenfrost effect</a></b><br>
Copper cooling in liquid nitrogen. Boiling curve rebuilt from the measurements and compared with a heat-transfer model.
</td>
<td width="33%" valign="top">
<a href="https://github.com/santinoviviani/conductance-quantization"><img src="https://github.com/santinoviviani/conductance-quantization/raw/main/figures/traces_in_g0.png"></a>
<br><b><a href="https://github.com/santinoviviani/conductance-quantization">Conductance quantization</a></b><br>
Copper nanocontacts whose conductance drops in flat steps as they break. Measurement electronics, re-analysis and a Monte Carlo model.
</td>
<td width="33%" valign="top">
<a href="https://github.com/santinoviviani/eddy-current-metal-detector"><img src="https://github.com/santinoviviani/eddy-current-metal-detector/raw/main/figures/change_by_sample.png"></a>
<br><b><a href="https://github.com/santinoviviani/eddy-current-metal-detector">Metal detector</a></b><br>
A Colpitts oscillator that detects non-magnetic metals, explained with an eddy-current model.
</td>
</tr>
</table>

<br>

## Personal project: Hi-lights

**[Luces-Wifi](https://github.com/santinoviviani/Luces-Wifi)** · a Windows and Android app that controls my smart lights (Tuya and Magic Home) and a pet feeder from one screen, with groups, moods, schedules and a demo mode. Lights are controlled over the local network, and Tuya's cloud is used away from home. Flask server and a web interface.

<img src="https://github.com/santinoviviani/Luces-Wifi/raw/main/docs/captura.png" width="70%">

<br>

## About me

- Physics student at UBA, with a technical background in electromechanics.
- I like problems where you have to measure something, clean the data and get to a conclusion someone can use.
- Most of my work is in Python: data analysis, statistics, machine learning and numerical simulation.
- In the lab: oscilloscope, analog electronics and building measurement setups.
- Looking for a first role in **data analysis**, **research and development**, **instrumentation** or **energy**, compatible with my studies.

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white) ![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)

Python (NumPy, pandas, SciPy, Matplotlib, scikit-learn, XGBoost, PyTorch) · Jupyter · pytest · Flask · HTML/CSS/JavaScript · Git · LaTeX · electronics and lab instrumentation (oscilloscope, analog circuits)

## Education

- **B.Sc. in Physical Sciences** (Licenciatura en Ciencias Físicas) — University of Buenos Aires · 2022 – present
- **Electromechanical Technician** — E.E.T. N.º 2 Presbítero José María Colombo · 2014 – 2020

## Languages

Spanish (native) · English (advanced)

<details>
<summary><b>En español</b></summary>

<br>

Soy estudiante avanzado de la Licenciatura en Ciencias Físicas en la UBA y técnico electromecánico. Me gustan los problemas en los que hay que medir algo, limpiar los datos y llegar a una conclusión que le sirva a alguien, y casi todo ese trabajo lo hago en Python: análisis de datos, estadística, machine learning y simulación numérica.

- **[Predicción del GP de Las Vegas 2026](https://github.com/santinoviviani/f1-las-vegas-2026-prediction):** grilla, primera vuelta, safety car y llegada predichos antes de la clasificación y comparados con la carrera real.
- **[Simulaciones de fluidos](https://github.com/santinoviviani/fluid-dynamics-simulations):** trayectorias con Runge–Kutta, una red neuronal informada por la física y métodos espectrales, validados contra soluciones exactas.
- **[Efecto Leidenfrost](https://github.com/santinoviviani/leidenfrost-liquid-nitrogen)**, **[cuantización de la conductancia](https://github.com/santinoviviani/conductance-quantization)** y **[detector de metales](https://github.com/santinoviviani/eddy-current-metal-detector):** proyectos de laboratorio con montaje, medición y un modelo en Python.
- **[Hi-lights](https://github.com/santinoviviani/Luces-Wifi):** una app para Windows y Android que maneja mis luces Tuya y Magic Home y el comedero de la mascota.

Busco una primera experiencia en análisis de datos, investigación y desarrollo, instrumentación o energía, compatible con la cursada.

</details>
