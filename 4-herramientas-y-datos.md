# 4. Herramientas y datos

[Volver al inicio](README.md)

## Lo que necesitas

- Una computadora con conexión a internet. Una laptop común alcanza para todo el nivel básico e intermedio.
- Ninguna licencia: todos los programas de esta página se pueden usar gratis.

## Empieza sin instalar nada

[Google Colab](https://colab.research.google.com/) ejecuta Python en el navegador con una cuenta de Google. Úsalo las primeras semanas, o siempre si tu computadora es lenta.

## Instalación en tu computadora

1. Instala Python desde [python.org](https://www.python.org/downloads/).
2. Instala [Visual Studio Code](https://code.visualstudio.com/docs/python/python-tutorial) y su extensión de Python.
3. Crea una carpeta para tu proyecto y abre una terminal ahí.
4. Crea y activa un entorno virtual. Así las librerías de un proyecto no afectan a otro.

En macOS o Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

En Windows:

```powershell
py -m venv .venv
.venv\Scripts\activate
```

5. Instala las librerías de tu etapa.

**Base, para todos:**

```bash
pip install numpy scipy pandas matplotlib jupyterlab scikit-learn pint openpyxl
```

**Ingeniería Química:**

```bash
pip install cantera CoolProp thermo rdkit pyomo
```

**Energías Renovables:**

```bash
pip install pvlib windpowerlib pypsa pandapower
```

Probé los tres grupos con Python 3.14 en macOS y se instalaron sin errores. Si alguno falla en tu equipo, usa Colab o la versión anterior de Python.

## Comprueba que funciona

### Ingeniería Química: temperatura de flama del metano

```python
import cantera as ct

gas = ct.Solution("gri30.yaml")
for phi in (0.6, 0.8, 1.0, 1.2):
    gas.TP = 300, ct.one_atm
    gas.set_equivalence_ratio(phi, "CH4", "O2:1, N2:3.76")
    gas.equilibrate("HP")          # adiabático, a presión constante
    print(f"phi = {phi:.1f}  ->  T = {gas.T:.0f} K")
```

Resultado esperado:

```text
phi = 0.6  ->  T = 1666 K
phi = 0.8  ->  T = 1997 K
phi = 1.0  ->  T = 2226 K
phi = 1.2  ->  T = 2137 K
```

Aquí `phi` es la relación de equivalencia: 1.0 es la mezcla estequiométrica.

### Energías Renovables: sol que recibe un panel en Hermosillo

```python
import pandas as pd
import pvlib

sitio = pvlib.location.Location(29.07, -110.96, tz="America/Hermosillo", altitude=210)
horas = pd.date_range("2026-06-21", periods=24, freq="1h", tz=sitio.tz)
sol = sitio.get_solarposition(horas)
cielo = sitio.get_clearsky(horas)

plano = pvlib.irradiance.get_total_irradiance(
    surface_tilt=29, surface_azimuth=180,
    solar_zenith=sol["apparent_zenith"], solar_azimuth=sol["azimuth"],
    dni=cielo["dni"], ghi=cielo["ghi"], dhi=cielo["dhi"],
)
kwh_m2 = plano["poa_global"].fillna(0).sum() / 1000
print(f"Irradiación sobre el panel: {kwh_m2:.1f} kWh/m² en el día")
```

Resultado esperado:

```text
Irradiación sobre el panel: 7.0 kWh/m² en el día
```

Es un cálculo de cielo despejado. Un día con nubes da menos.

## Herramientas que también te pedirán en el trabajo

| Herramienta | Para qué | Dónde aprenderla | Idioma |
|---|---|---|---|
| Git y GitHub | Guardar versiones y mostrar tu portafolio | [Pro Git](https://git-scm.com/book/es/v2) | Español |
| SQL | Consultar bases de datos de planta | [SQLBolt](https://sqlbolt.com/) | Inglés |
| Jupyter | Mezclar código, gráficas y explicación | [jupyter.org](https://jupyter.org/) | Inglés |
| Pint | Evitar errores de unidades | [Documentación de Pint](https://pint.readthedocs.io/en/stable/) | Inglés |
| Streamlit | Convertir un cálculo en una página web | [Documentación de Streamlit](https://docs.streamlit.io/get-started) | Inglés |

Excel y Power BI también siguen apareciendo en las vacantes. No los descuides.

## Datos abiertos para practicar

### Ingeniería Química

| Fuente | Qué contiene |
|---|---|
| [NIST Chemistry WebBook](https://webbook.nist.gov/chemistry/) | Propiedades termodinámicas y espectros |
| [PubChem](https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest) | Compuestos químicos, consultables desde Python |
| [Combined Cycle Power Plant, UCI](https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant) | Operación de una central de ciclo combinado. Sirve para las dos especialidades |
| [Gas Sensor Array Drift, UCI](https://archive.ics.uci.edu/dataset/224/gas+sensor+array+drift+dataset) | Mediciones de sensores de gases |

### Energías Renovables

| Fuente | Qué contiene |
|---|---|
| [NASA POWER](https://power.larc.nasa.gov/) | Radiación, viento y temperatura de todo el mundo. Probé una consulta y respondió bien |
| [NSRDB](https://nsrdb.nlr.gov/) | Radiación solar detallada |
| [Global Wind Atlas](https://globalwindatlas.info/) | Mapas de viento |
| [Open-Meteo](https://open-meteo.com/) | Clima histórico y pronóstico |
| [Solar Power Generation Data, Kaggle](https://www.kaggle.com/datasets/anikannal/solar-power-generation-data) | Generación y sensores de plantas solares |
| [CENACE](https://www.cenace.gob.mx/) | Mercado eléctrico de México |
| [Red Eléctrica](https://www.ree.es/es/datos/apidatos) | Generación y demanda de España |
| [ENTSO-E](https://transparency.entsoe.eu/) | Sistema eléctrico europeo |

[PVGIS](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis_en), otra fuente solar muy usada, estaba fuera de servicio el 26 de diciembre de 2026. Mientras vuelve, usa NASA POWER. Algunos tutoriales de pvlib dependen de PVGIS y pueden fallar por eso.
