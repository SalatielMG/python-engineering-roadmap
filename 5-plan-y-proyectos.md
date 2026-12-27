# 5. Plan de estudio, proyectos y trabajo

[Volver al inicio](README.md)

## Plan de dos semestres

Está pensado para 6 a 8 horas por semana, junto con tus materias. Los tiempos son aproximados y parten de la duración que publican los cursos.

| Etapa | Semanas | Qué haces | Sabes que terminaste cuando |
|---|---|---|---|
| 1. Programación | 1 a 10 | Un curso base completo | Escribes un programa de 100 líneas con funciones y sin copiarlo |
| 2. Python científico | 11 a 16 | NumPy, pandas, Matplotlib y SciPy | Resuelves los seis puntos de la [prueba de la base](1-base-python.md#cómo-saber-si-ya-terminaste-la-base) |
| 3. Especialidad | 17 a 26 | El curso recomendado de tu especialidad y una librería | Repites con Python un problema de tus materias y el resultado coincide |
| 4. Proyecto | 27 a 32 | Un proyecto propio, publicado en GitHub | Otra persona puede ejecutarlo siguiendo tus instrucciones |

**Si tienes menos tiempo:** recorta la etapa 3, no la 2. Sin Python científico, las librerías de tu especialidad se vuelven recetas que copias sin entender.

### Tres hábitos que hacen la diferencia

1. **Resuelve tus tareas reales con Python.** Hazlas a mano o en Excel y luego compáralas.
2. **Revisa las unidades y el orden de magnitud.** El código puede correr sin errores y dar un resultado imposible.
3. **Usa la IA para entender, no para saltarte el ejercicio.** Pídele que te explique un error. Si no puedes explicar tu código, todavía no es tuyo.

---

## Proyectos para tu portafolio

Dos proyectos bien explicados valen más que diez certificados sin práctica. Hazlos en orden.

### Ingeniería Química

| Nivel | Proyecto | Datos o herramienta | Qué demuestra |
|---|---|---|---|
| Básico | Ajustar la constante cinética de una reacción con datos de laboratorio | Tus prácticas, SciPy | Manejo de datos y regresión |
| Intermedio | Comparar refrigerantes en un ciclo de refrigeración | CoolProp | Termodinámica aplicada |
| Intermedio | Simular y sintonizar un control PID de temperatura | Simulador de TCLab | Control de procesos |
| Avanzado | Optimizar una mezcla de productos al menor costo | Pyomo | Optimización y criterio económico |

### Energías Renovables

| Nivel | Proyecto | Datos o herramienta | Qué demuestra |
|---|---|---|---|
| Básico | Comparar el recurso solar o eólico de tres ciudades | NASA POWER, pandas | Series de tiempo y visualización |
| Intermedio | Estimar la generación anual de un techo solar | pvlib, NASA POWER | Modelado fotovoltaico |
| Intermedio | Encontrar inversores con bajo rendimiento en una planta | Solar Power Generation Data (Kaggle) | Análisis de operación |
| Avanzado | Calcular la mezcla de solar, viento y baterías más barata para una demanda | PyPSA | Planeación energética |

### Para las dos especialidades

Predecir la potencia de una central de ciclo combinado con los [datos de UCI](https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant) y scikit-learn. Es un buen primer proyecto de aprendizaje automático.

### Qué debe incluir cada proyecto

- El problema en dos o tres frases, sin tecnicismos.
- De dónde salieron los datos.
- El código ordenado y la lista de librerías.
- Una o dos gráficas con unidades.
- El resultado, comparado con un cálculo a mano, un libro o un valor publicado.
- Las limitaciones: qué supusiste y qué no consideraste.

---

## Cómo se usa en el trabajo

| Puesto | Especialidad | Qué harías con Python | Qué más conviene saber |
|---|---|---|---|
| Ingeniería de procesos | Química | Automatizar cálculos y analizar datos de planta | Aspen Plus o HYSYS, Excel |
| Análisis de datos de proceso | Química | Detectar desviaciones y hacer modelos | SQL, estadística, Power BI |
| Control y automatización | Química | Simular y ajustar controladores | PLC, DCS, instrumentación |
| Laboratorio e investigación | Química | Procesar mediciones y ajustar modelos | Diseño de experimentos |
| Desempeño de plantas solares | Renovables | Comparar generación real y esperada | SCADA, SQL, PVsyst |
| Recurso eólico | Renovables | Analizar viento y energía anual | WAsP o windPRO |
| Planeación y redes | Renovables | Modelar escenarios y flujos de potencia | Mercado eléctrico, optimización |

### Qué piden algunas vacantes reales

Es una muestra pequeña y de empresas internacionales. No es un estudio de mercado, así que revisa también las vacantes de tu país.

- **[Solar Performance Engineer, Blue Sky Utility](https://apply.workable.com/blue-sky-utility/jobs/view/72E9E8F9F1.md)** (noviembre de 2026): Python con pandas, SQL y datos SCADA.
- **[Operational Performance Engineer, Origis Energy](https://job-boards.greenhouse.io/origisenergy/jobs/5753532004)**: PVsyst, PlantPredict o pvlib, Power BI y experiencia con Python.
- **[Process Data Analytics Engineer, Nouryon](https://www.rasayanika.com/?p=130722)** † (2026, industria química): Python, R, SQL, estadística y Power BI.

La lección es la misma en las dos especialidades: **Python suma cuando va junto con tu ingeniería, SQL y el programa estándar del sector.** Por sí solo no reemplaza ninguna de las tres cosas.

### Antes de buscar prácticas

- [ ] Dos proyectos publicados en GitHub, con instrucciones claras.
- [ ] Un curso base terminado, con certificado si lo ofrece gratis.
- [ ] SQL básico: consultar, filtrar y unir tablas.
- [ ] Manejo básico del programa de tu sector: Aspen, HYSYS o PVsyst.
- [ ] Puedes explicar un proyecto tuyo en tres minutos, en español y en inglés.
