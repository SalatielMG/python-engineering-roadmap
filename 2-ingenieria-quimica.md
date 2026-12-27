# 2. Python para Ingeniería Química

Requisito: haber terminado la [base de Python](1-base-python.md), incluida la parte de NumPy, pandas y SciPy.

[Volver al inicio](README.md)

## Qué materia se conecta con qué herramienta

| Materia | Qué harás con Python | Librerías |
|---|---|---|
| Balances de materia y energía | Resolver sistemas de ecuaciones | NumPy, SciPy |
| Termodinámica | Propiedades, equilibrio de fases, ciclos | CoolProp, thermo |
| Cinética y reactores | Integrar ecuaciones y ajustar constantes | SciPy, Cantera |
| Control de procesos | Simular y sintonizar un PID | SciPy, TCLab |
| Diseño y optimización | Minimizar costos, planear producción | Pyomo |
| Simulación de procesos | Diagramas de flujo y análisis económico | BioSTEAM, IDAES, DWSIM |
| Química y laboratorio | Moléculas, espectros, datos experimentales | RDKit, pandas |

---

## En español

No encontré un curso completo y actual en español que cubra termodinámica, reactores y simulación con Python. Lo mejor es combinar estos.

### Gratuitos

| Recurso | Tema | Detalles |
|---|---|---|
| **[Python en la Ingeniería Química, CAChemE](https://www.cacheme.org/python-ingenieria-quimica/)** (recomendado) | Ecuaciones diferenciales y optimización | Ejemplos y video de ingenieros químicos. Es de 2013 |
| [Programación matemática con Pyomo, CAChemE](https://www.cacheme.org/curso-de-programacion-matematica-con-pyomo/) | Optimización | Taller de 2020 para estudiantes con bases de programación |
| [Simulación con COCO Simulator, CAChemE](https://www.cacheme.org/curso-simulacion-procesos-quimicos-coco-simulator/) | Simulación de procesos | No usa Python. Sirve para aprender simulación sin licencia de Aspen |

### De paga

| Curso | Duración publicada | Detalles |
|---|---|---|
| **[Análisis de sistemas térmicos usando Python, UC de Chile](https://www.coursera.org/learn/analisis-sistemas-termicos-usando-python)** (recomendado) | Unas 12 horas | Propiedades, ciclos de potencia y refrigeración, con 4 proyectos en Python. Nivel intermedio. También sirve para energías renovables |

---

## En inglés

### Gratuitos

| Recurso | Tema | Detalles |
|---|---|---|
| **[pycse, Carnegie Mellon](https://kitchingroup.cheme.cmu.edu/pycse/intro.html)** (recomendado para empezar) | Métodos numéricos | Libro de John Kitchin, nacido de un curso de Ingeniería Química: ecuaciones diferenciales, regresión, optimización e incertidumbre |
| **[Process Dynamics and Control, BYU](https://apmonitor.com/pdc/)** (recomendado para control) | Control de procesos | Curso completo, con ejercicios y laboratorio TCLab |
| [Introduction to Chemical Engineering Analysis, Notre Dame](https://jckantor.github.io/CBE20255/) | Balances de materia y energía | Cuadernos de Jeffrey Kantor |
| [Chemical Process Control, Notre Dame](https://jckantor.github.io/CBE30338/) | Control de procesos | Cuadernos del mismo autor |
| [Chemical Reaction Engineering in Python](https://github.com/FiammettaC/Chemical-Reaction-Engineering-in-Python) | Reactores | Curso práctico hecho para acompañar una materia de ingeniería de reacciones |
| [ND Pyomo Cookbook](https://jckantor.github.io/ND-Pyomo-Cookbook/README.html) y [MO-Book](https://mobook.github.io/MO-book/intro.html) | Optimización | Mezclas, transporte, producción y programación de plantas |
| [Machine Learning for Engineers, BYU](https://apmonitor.com/pds/) | Aprendizaje automático | Tómalo al final, con casos de ingeniería |
| [LearnChemE](https://learncheme.com/) | Teoría de Ingeniería Química | Videos y simulaciones para repasar conceptos |

**Sobre TCLab:** es un kit físico con Arduino para practicar control de temperatura. No es obligatorio comprarlo. El [curso de BYU en GitHub](https://github.com/APMonitor/data_science) permite usar un simulador: se cambia `TCLab()` por `TCLabModel()`.

### De paga

| Recurso | Tipo | Detalles |
|---|---|---|
| [Process Dynamics and Control with Python, AIChE](https://www.aiche.org/ili/academy/courses/ela272/process-dynamics-and-control-python) † | Curso | Del mismo profesor que el curso gratuito de BYU. Págalo solo si te sirve el respaldo de AIChE |
| [Thermodynamics + Python, Udemy](https://www.udemy.com/course/thermodynamics-python-for-process-and-mechanical-engineers/) † | Curso | Propiedades con CoolProp e intercambiadores de calor |
| *Chemical and Biomedical Engineering Calculations Using Python*, Jeffrey J. Heys (Wiley) | Libro | Cálculos típicos de la carrera resueltos con Python. Búscalo en tu biblioteca |

---

## Si lo tuyo es más química que ingeniería

Para laboratorio, química computacional o farmacéutica. Todo está en inglés.

| Recurso | Costo | Detalles |
|---|---|---|
| **[Scientific Computing for Chemists with Python](https://weisscharlesj.github.io/SciCompforChemists/notebooks/introduction/intro.html)** (recomendado) | Gratis | Libro de Charles Weiss. Empieza desde cero e incluye un capítulo de RDKit |
| [TeachOpenCADD](https://projects.volkamerlab.org/teachopencadd/) | Gratis | Diseño de fármacos asistido por computadora |
| [MolSSI Education](https://education.molssi.org/) | Gratis | Programación para ciencias moleculares |
| [Python for Chemists](https://www.cambridge.org/core/books/python-for-chemists/EB7C42C709D12FE0EF3D8D49F8CFAAAB), Christian Hill (Cambridge, 2023) | De paga | Libro de texto |

---

## Librerías especializadas

Todas son gratuitas y tienen la documentación en inglés.

| Librería | Úsala para | Cuándo aprenderla |
|---|---|---|
| [CoolProp](https://coolprop.org/) | Propiedades de fluidos: agua, refrigerantes, mezclas | Primero |
| [Cantera](https://cantera.org/) | Combustión, cinética y reactores | Primero |
| [thermo](https://thermo.readthedocs.io/) y [chemicals](https://chemicals.readthedocs.io/) | Equilibrio de fases y propiedades de sustancias | Después |
| [Pyomo](https://www.pyomo.org/) | Optimización | Después |
| [RDKit](https://github.com/rdkit/rdkit) | Moléculas y estructuras químicas | Si vas por el lado de química |
| [BioSTEAM](https://biosteam.readthedocs.io/en/latest/tutorial/index.html) | Simulación y costos de biorrefinerías | Avanzado |
| [IDAES](https://idaes-pse.readthedocs.io/en/stable/) | Modelado y optimización de procesos | Avanzado |
| [DWSIM](https://github.com/DanWBR/dwsim) | Simulador gratuito, parecido en uso a Aspen | Junto con tu materia de simulación |

**Python no sustituye a Aspen Plus o HYSYS.** Las empresas los siguen pidiendo. Aprende uno en tu universidad y usa Python para automatizar cálculos y analizar resultados.

Siguiente paso: [instalar las herramientas](4-herramientas-y-datos.md) y [elegir un proyecto](5-plan-y-proyectos.md).
