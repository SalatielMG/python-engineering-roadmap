# 1. Base de Python

Esta etapa es igual para Ingeniería Química y Energías Renovables. Tiene dos partes: primero aprendes a programar y luego aprendes las librerías que usa la ingeniería.

[Volver al inicio](README.md)

## Qué debes dominar

**Parte A, programación:** variables, condicionales, ciclos, funciones, listas y diccionarios, lectura de archivos, manejo de errores.

**Parte B, Python científico:**

| Librería | Para qué la usarás |
|---|---|
| NumPy | Cálculos con vectores y matrices |
| pandas | Tablas de datos: laboratorio, sensores, plantas |
| Matplotlib | Gráficas para reportes |
| SciPy | Ecuaciones diferenciales, ajuste de curvas, raíces, optimización |

No pases a tu especialidad sin la parte B. Es la que conecta la programación con tus materias.

---

## En español

### Gratuitos

| Recurso | Parte | Por qué vale la pena |
|---|---|---|
| **[Fundamentos de Python 1, Cisco](https://www.netacad.com/es/courses/python-essentials-1)** (recomendado) | A | Curso guiado desde cero, en español |
| [Certificación de Python, freeCodeCamp](https://www.freecodecamp.org/espanol/learn/python-v9/) † | A | Práctica en el navegador, con examen y certificado gratuitos |
| [Python para todos](https://es.py4e.com/) | A | Libro y videos de Charles Severance. El sitio en español avisa que sigue en construcción |
| [Hello-Python, MoureDev](https://github.com/mouredev/Hello-Python) | A | Curso con código en GitHub, para principiantes |
| **[Python para científicos e ingenieros, CAChemE](https://www.cacheme.org/curso-online-python-cientifico-ingenieros/)** (recomendado) | B | NumPy, Matplotlib y SciPy con ejemplos de ingeniería. Es de 2015: los conceptos sirven, pero instala las versiones actuales |

**Para consultar mientras estudias:**

- [Aprende con Alf](https://aprendeconalf.es/docencia/python/): apuntes y ejercicios.
- [El Libro de Python](https://ellibrodepython.com/): explicaciones cortas por tema.
- [Tutorial oficial de Python](https://docs.python.org/es/3/tutorial/): la referencia oficial, traducida.

### De paga

| Curso | Duración publicada | Detalles |
|---|---|---|
| **[Programación en Python, Universidad de los Andes](https://www.coursera.org/learn/programacion-python)** (recomendado) | Unas 60 horas | 4 módulos. Es el más completo de los de paga en español |
| [Python: de cero a usuario, UNAM](https://www.coursera.org/learn/python-usuario) | Unas 25 horas | Usa Jupyter desde el inicio e incluye un video sobre Python en energía eólica |
| [Introducción a la programación en Python I, UC de Chile](https://www.coursera.org/learn/aprendiendo-programar-python) | 2 semanas a 10 h | El de más alumnos de esta lista: más de 355 000 |
| [Programación con Python, nivel básico, UNAL](https://www.coursera.org/learn/programacion-con-python-basico) | 4 semanas a 10 h | 6 módulos |
| [Python: aprender a programar, UPV](https://www.edx.org/es/learn/python/universitat-politecnica-de-valencia-python-aprender-a-programar) | 8 semanas a 3-4 h | En edX, se puede auditar gratis. La ficha marca idioma «inglés», aunque el título y el temario están en español: revisa el primer video |
| [Curso de Python, Platzi](https://platzi.com/cursos/python/) | Consultar | Por suscripción |

---

## En inglés

### Gratuitos

| Recurso | Parte | Por qué vale la pena |
|---|---|---|
| **[CS50P, Harvard](https://cs50.harvard.edu/python/)** (recomendado) | A | 10 semanas, 3 a 9 h por semana. Problemas exigentes, proyecto final y certificado gratuito |
| [Python Programming MOOC, Universidad de Helsinki](https://programming-26.mooc.fi/) | A | Muchísimos ejercicios. Son dos cursos de 5 ECTS, cada uno con examen. La edición 2026 cierra a fin de año: busca la de 2027 |
| [6.100L, MIT](https://ocw.mit.edu/courses/6-100l-introduction-to-cs-and-programming-using-python-fall-2022/) | A | Clases completas del MIT, con más enfoque en computación |
| [Python for Everybody](https://www.py4e.com/) | A | El más pausado. Bueno si CS50P te resulta pesado |
| **[Python Numerical Methods, Berkeley](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/Index.html)** (recomendado) | B | Libro escrito para ingeniería: de Python básico a métodos numéricos |
| [Programming for Engineers, BYU](https://apmonitor.com/che263/) | A y B | Curso de Ingeniería Química con Python y hojas de cálculo |
| [Scientific Python Lectures](https://lectures.scientific-python.org/) | B | NumPy, SciPy y Matplotlib en un solo lugar |
| [Kaggle Learn: Python](https://www.kaggle.com/learn/python) y [pandas](https://www.kaggle.com/learn/pandas) | A y B | Lecciones cortas con ejercicios en el navegador |

**Libros que se leen gratis en línea:**

- [Think Python, 3.ª edición](https://allendowney.github.io/ThinkPython/): para aprender a programar.
- [Python for Data Analysis, 3.ª edición](https://wesmckinney.com/book/): pandas, escrito por su creador.
- [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/): NumPy, pandas, gráficas y aprendizaje automático.
- [Automate the Boring Stuff](https://automatetheboringstuff.com/): automatizar Excel, archivos y tareas repetitivas.

### De paga

| Curso | Duración publicada | Detalles |
|---|---|---|
| **[Python for Everybody, Universidad de Míchigan](https://www.coursera.org/specializations/python)** (recomendado si necesitas certificado) | Unas 79 horas | 5 cursos. Ofrece doblaje al español hecho con IA |
| [CS50P con certificado verificado, edX](https://www.edx.org/learn/python/harvard-university-cs50-s-introduction-to-programming-with-python) | 10 semanas | El mismo curso gratuito. Solo paga si te piden un certificado verificado |
| [100 Days of Code, Udemy](https://www.udemy.com/course/100-days-of-code/) † | Unas 56 horas de video | 100 proyectos. Más general que de ingeniería. Udemy hace descuentos frecuentes |

---

## Cómo saber si ya terminaste la base

Intenta esto sin copiar una solución:

1. Lee un archivo CSV con pandas y quita las filas con datos faltantes.
2. Calcula promedio, máximo y desviación estándar por grupo.
3. Haz una gráfica con título, unidades en los ejes y leyenda.
4. Ajusta una curva a datos experimentales con `scipy.optimize.curve_fit`.
5. Resuelve una ecuación diferencial con `scipy.integrate.solve_ivp`.
6. Organiza el código en funciones que otra persona pueda entender.

Si puedes con los seis puntos, pasa a tu especialidad: [Ingeniería Química](2-ingenieria-quimica.md) o [Energías Renovables](3-energias-renovables.md).
