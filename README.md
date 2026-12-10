# Modelado Estocástico del IPC México: Cadenas de Markov y Simulación Monte Carlo

Análisis cuantitativo y simulación probabilística del comportamiento diario del **Índice de Precios y Cotizaciones (S&P/BMV IPC)** de la Bolsa Mexicana de Valores mediante una **Cadena de Markov de tiempo discreto y primer orden**, acoplada a un **Generador de Números Pseudoaleatorios (LCG)** implementado desde cero y validado estadísticamente para ejecutar **10,000 simulaciones de Monte Carlo**.

---

## 🎯 Objetivo del Proyecto
Evaluar la dinámica estocástica de corto plazo del mercado bursátil mexicano bajo la hipótesis débil de eficiencia de mercado (Roberts, 1967), logrando:
* Discretizar los rendimientos porcentuales diarios del IPC en tres regímenes de mercado (**Bajista**, **Neutral** y **Alcista**) delimitados por los percentiles 33 y 67 de la serie histórica (2021–2026).
* Implementar y auditar un **Generador Congruencial Lineal (LCG)** con parámetros de Knuth ($a = 1,664,525$, $c = 1,013,904,223$, $m = 2^{32}$) cumpliendo el Teorema de Hull-Dobell.
* Calibrar la matriz de transición $3 \times 3$ y proyectar escenarios de precio de cierre mediante muestreo por transformada inversa (método de la ruleta) en Monte Carlo.

---

## 🗂️ Estructura del Repositorio

```text
ipc-mexico-markov-montecarlo/
├── README.md                                # Guía técnica, requisitos y pasos de reproducción
├── requirements.txt                         # Librerías y versiones requeridas en Python
├── docs/
│   └── Documento_Teorico_IPC_Markov.pdf     # Marco teórico, demostraciones, pruebas RNG y análisis
├── data/
│   └── IPC_MEXICO.csv                       # Serie histórica diaria del S&P/BMV IPC (^MXX)
└── src/
    └── modelo_ipc_markov_montecarlo.py      # Código fuente modularizado y comentado
```


## ⚙️ Requisitos del Entorno

* **Lenguaje:** Python 3.9 o superior.
* **Librerías necesarias:** `numpy`, `pandas`, `matplotlib`, `scipy`, `yfinance` (especificadas en `requirements.txt`).
* **Nota sobre el RNG:** Las simulaciones estocásticas utilizan exclusivamente el algoritmo LCG programado de forma nativa en Python, sin depender de módulos externos como `random` o `np.random`.

## 🚀 Instrucciones de Ejecución Paso a Paso

1. **Clona el repositorio** en tu máquina local y accede al directorio:

   ```bash
   git clone [https://github.com/Miguel-Sandoval-Millan/ipc-mexico-markov-montecarlo.git](https://github.com/Miguel-Sandoval-Millan/ipc-mexico-markov-montecarlo.git)
   cd ipc-mexico-markov-montecarlo
   ```
2. **Crea un entorno virtual (recomendado) e instala las dependencias

   ```bash
   python -m venv venv
   source venv/bin/activate        # En Windows: venv\Scripts\activate
   pip install -r requirements.txt

    ```
4. **Ejecuta el modelo principal

   ```bash
   python src/modelo_ipc_markov_montecarlo.ipynb
   ```

## 📊 Principales Resultados y Hallazgos

* **Validación del Generador LCG ($n = 10,000$):**
  * **Prueba Chi-Cuadrada ($\alpha = 0.05, gl = 9$):** Estadístico $\chi^2 = 5.0400 < 16.9190$ (Aprobada).
  * **Prueba Kolmogorov-Smirnov:** Estadístico $D = 0.00645$ con $p\text{-valor} = 0.79705 > 0.05$ (Aprobada).
  * **Autocorrelación (rezagos 1–20):** Coeficientes acotados dentro de $\pm 0.02$, confirmando independencia serial.
* **Matriz de Transición y Eficiencia de Mercado:** Las probabilidades de transición empíricas oscilaron entre $0.295$ y $0.366$ (cercanas a la distribución uniforme $1/3$), aportando evidencia empírica consistente con la forma débil de eficiencia del mercado mexicano.
* **Validación Out-of-Sample:** En la evaluación sobre el día oculto de prueba, la proyección Monte Carlo estimó un cierre de **66,983.87 pts** frente al valor observado de **67,954.55 pts**, alcanzando un **error porcentual absoluto de 1.43%**.

## 👥 Autoría

Proyecto cuantitativo desarrollado en colaboración académica por **Miguel Sandoval Millán, Adair Chávez Servín, Miguel Ángel Chávez Arreola y Aldo Hernández Pérez** (Licenciatura en Actuaría y Ciencia de Datos).
```[cite: 38]
