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
