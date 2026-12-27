# 3. Python para Energías Renovables

Requisito: haber terminado la [base de Python](1-base-python.md), incluida la parte de NumPy, pandas y SciPy. Aquí pandas es lo más importante, porque trabajarás con series de tiempo de clima, generación y consumo.

[Volver al inicio](README.md)

## Qué área se conecta con qué herramienta

| Área | Qué harás con Python | Librerías |
|---|---|---|
| Solar fotovoltaica | Estimar generación y detectar pérdidas | pvlib, PySAM |
| Eólica | Curvas de potencia, estelas, energía anual | windpowerlib, PyWake, FLORIS |
| Operación de plantas | Analizar datos de sensores y fallas | pandas, OpenOA |
| Redes eléctricas | Flujos de potencia | pandapower, PyPSA |
| Planeación energética | Decidir cuánta generación y almacenamiento instalar | PyPSA, oemof, Pyomo |
| Almacenamiento | Simular baterías | PyBaMM |
| Pronóstico | Predecir generación y demanda | scikit-learn |

Conviene elegir **un área** para especializarte: solar, eólica o redes.

---

## En español

### Gratuitos

No encontré un curso gratuito y completo en español de Python aplicado a renovables. Esto es lo más útil:

| Recurso | Tema | Detalles |
|---|---|---|
| [Introducción a la energía solar fotovoltaica, UPV](https://www.edx.org/es/learn/solar-energy/universitat-politecnica-de-valencia-introduccion-a-la-energia-solar-fotovoltaica-el-modulo-fotovoltaico) | Teoría solar | 4 semanas a 3-4 h. No usa Python, pero te da la base técnica. Se toma en edX: revisa si puedes auditarlo |
| [Python para científicos e ingenieros, CAChemE](https://www.cacheme.org/curso-online-python-cientifico-ingenieros/) | Python científico | Prepara el terreno para pvlib y PyPSA |

### De paga

| Curso | Duración publicada | Detalles |
|---|---|---|
| **[Ciencia de datos energéticos, Universidad Nacional de Colombia](https://www.coursera.org/learn/ciencia-de-datos-energticos)** (recomendado) | 3 semanas a 10 h | Cada módulo une un tema del sector eléctrico con uno de ciencia de datos, con laboratorios en Python. Calificación de 4.8 con 35 reseñas |
| [Análisis de sistemas térmicos usando Python, UC de Chile](https://www.coursera.org/learn/analisis-sistemas-termicos-usando-python) | Unas 12 horas | Útil para geotermia, solar térmica y biomasa |
| [IA para Energías Renovables, Universidad de los Andes](https://ciencias.uniandes.edu.co/images/edco/corporativos/2026/ia-energias-renovables-0726.pdf) (folleto PDF) | 40 horas, virtual | Python, aprendizaje automático, solar, eólica, geotermia e hidrógeno. El texto que revisé no indica el precio: pregunta antes de inscribirte |

La Universidad de Almería tuvo un [curso de 40 horas de modelado fotovoltaico con Python y pvlib](https://www.ual.es/application/files/3817/1189/6894/Propuesta_Python_UAL_Study_Abroad.pdf). No pude confirmar que tenga una edición abierta.

---

## En inglés

### Gratuitos

| Recurso | Tema | Detalles |
|---|---|---|
| **[Data Science for Energy System Modelling, TU Berlin](https://fneum.github.io/data-science-for-esm/)** (recomendado para empezar) | Sistemas energéticos | El más completo de esta guía para renovables. Va de Python básico a mercados eléctricos, redes y expansión de capacidad. Incluye videos |
| **[Tutoriales de pvlib](https://pv-tutorials.github.io/)** (recomendado para solar) | Solar | Talleres de 2026 que corren en Google Colab, sin instalar nada |
| [Taller de pvlib en el Tec de Monterrey](https://github.com/PV-Tutorials/2026_pvlib_tec_de_monterrey) | Solar | Forma parte de los anteriores. No pide experiencia previa. El material está en inglés |
| [Assessing Solar](https://assessingsolar.org/) | Recurso solar | Guía para obtener y revisar datos de radiación |
| [Solar Energy, TU Delft](https://ocw.tudelft.nl/courses/solar-energy/) | Teoría solar | Material abierto de la universidad |
| [Python4WindEnergy, DTU](https://github.com/SamAct/Python4WindEnergy) | Eólica | Material de un curso de la Universidad Técnica de Dinamarca. Está en GitHub y puede tener código antiguo |
| [Materiales de aprendizaje de PyPSA](https://docs.pypsa.org/latest/user-guide/learning-materials/) | Redes y planeación | Lista oficial de cursos y talleres |
| [Computational Tools for Climate Science, Climatematch](https://comptools.climatematch.io/) | Datos de clima | Complemento para trabajar con datos climáticos |

### De paga

| Curso | Duración publicada | Detalles |
|---|---|---|
| **[Wind Energy, DTU](https://www.coursera.org/learn/wind-energy)** (recomendado para teoría eólica) | 3 semanas a 10 h | Más de 174 000 inscritos. Es teoría, no programación |
| [Wind resources for renewable energies, DTU](https://www.coursera.org/learn/wind-for-renewable-energies) | Consultar | Evaluación del recurso eólico |
| [Solar Energy, TU Delft en edX](https://www.edx.org/certificates/professional-certificate/delftx-solar-energy) | Varios cursos | Certificado profesional. Precio de lista encontrado: 597 dólares. Mira primero el material gratuito de la misma universidad |
| [Wind Energy Modeling Bootcamp, Udemy](https://www.udemy.com/course/wind-energy-modeling-bootcamp-hands-on-python/) † | Unas 6 horas | Modelado de aerogeneradores con Python |
| [Power System Analysis with Python, Udemy](https://www.udemy.com/course/power-system-analysis-with-python/) † | 4.5 horas | PyPSA y pandapower. Última actualización: enero de 2025 |

---

## Librerías especializadas

Todas son gratuitas y tienen la documentación en inglés.

| Librería | Úsala para | Cuándo aprenderla |
|---|---|---|
| [pvlib](https://pvlib-python.readthedocs.io/en/stable/) | Radiación y generación solar | Primero, si eliges solar |
| [windpowerlib](https://windpowerlib.readthedocs.io/en/stable/) | Potencia de aerogeneradores | Primero, si eliges eólica |
| [PyPSA](https://docs.pypsa.org/latest/) | Redes, mercados y planeación | Primero, si eliges redes |
| [pandapower](https://pandapower.readthedocs.io/en/latest/) | Flujos de potencia y cortocircuito | Después |
| [PySAM](https://nrel-pysam.readthedocs.io/en/main/) | Rendimiento y finanzas de proyectos, con los modelos de SAM | Después |
| [PyWake](https://topfarm.pages.windenergy.dtu.dk/PyWake/) y [FLORIS](https://natlabrockies.github.io/floris/) | Estelas en parques eólicos | Avanzado |
| [OpenOA](https://openoa.readthedocs.io/en/latest/) | Análisis de operación de parques eólicos | Avanzado |
| [oemof](https://oemof-solph.readthedocs.io/en/stable/) y [Calliope](https://calliope.readthedocs.io/en/stable/) | Modelos de sistemas energéticos | Avanzado |
| [PyBaMM](https://docs.pybamm.org/en/stable/) | Baterías | Avanzado |

**Ojo con los enlaces antiguos de NREL.** El laboratorio cambió de nombre y varias de sus páginas se mudaron: por ejemplo, de `nsrdb.nrel.gov` a `nsrdb.nlr.gov`. Los enlaces de esta guía ya están actualizados.

**Python no sustituye a PVsyst.** Es el programa que más aparece en las vacantes solares que revisé. Aprende lo básico y usa pvlib para comparar y automatizar.

Siguiente paso: [instalar las herramientas](4-herramientas-y-datos.md) y [elegir un proyecto](5-plan-y-proyectos.md).
