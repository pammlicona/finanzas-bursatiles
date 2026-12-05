# 📊 Terminal Cuantitativa Multiestrategia Long-Only

Sistema modular en Python para la auditoría automatizada de mercados financieros, cálculo vectorizado de indicadores técnicos y simulación histórica (*backtesting*) de estrategias de inversión bajo restricción institucional **Long-Only**.

Proyecto integrador desarrollado para el **Módulo VI: Indicadores Técnicos y Estrategias de Inversión** del *Diplomado en Finanzas Bursátiles Cuantitativas con Python*.

---

## 🌐 Acceso a Producción

* **Aplicación Web Interactiva (Streamlit Cloud):** `[Insertar aquí tu URL de Streamlit Cloud]`
* **Pipeline CI/CD Automatizado:** Ejecución periódica mediante GitHub Actions (`.github/workflows/scanner.yml`).

---

## 🎯 Alcance Funcional y Cesta de Activos

La plataforma integra **8 indicadores técnicos** clasificados en 4 dimensiones ortogonales (Tendencia, Momentum, Volatilidad y Volumen) y evalúa **27 estrategias cuantitativas** (24 individuales y 3 sistemas conjuntos de confirmación múltiple) libres de sesgo de anticipación (*Look-Ahead Bias*).

**Cesta de activos auditada por defecto:**
* **Renta Variable Tecnológica (NASDAQ - USD):** `AAPL`, `MSFT`, `NVDA`, `AMZN`, `META`, `TSLA`
* **Criptoactivos (24/7 - USD):** `BTC-USD`
* **Renta Variable Mexicana (BMV - MXN):** `AMXB.MX` (América Móvil)

> **Nota sobre divisas:** Los precios se consumen directamente de su mercado de origen vía Yahoo Finance (`yfinance`). Las emisoras `.MX` cotizan en **pesos mexicanos (MXN)**, mientras que las emisoras estadounidenses y `BTC-USD` cotizan en **dólares estadounidenses (USD)**.

---

## 🏗️ Arquitectura del Proyecto y Flujo Dual de Datos

El repositorio sigue el principio de separación de responsabilidades, articulando un **flujo asíncrono por lotes** (CI/CD hacia archivos estáticos JSON/CSV) con un **flujo interactivo bajo demanda** (descarga dinámica con memoria caché en Streamlit):

```text
finanzas-bursatiles/
├── .github/
│   └── workflows/
│       └── scanner.yml            # Pipeline CI/CD automatizado en GitHub Actions
├── data/
│   ├── latest_market_scan.json    # Última fotografía transversal del escáner
│   └── signals_log.csv            # Bitácora histórica acumulativa de señales
├── src/
│   ├── indicators.py              # Formulación matemática de los 8 indicadores técnicos
│   ├── strategies.py              # Motor vectorial de 27 estrategias Long-Only (Pos_ 1.0 / 0.0)
│   ├── backtester.py              # Cálculo de retornos con shift(1) y 4 métricas de desempeño
│   └── scanner.py                 # Auditor autónomo de regímenes y Mandato Global Sugerido
├── app.py                         # Interfaz interactiva en Streamlit (3 pestañas + Plotly)
├── .gitignore                     # Exclusión de entornos virtuales y archivos temporales
├── requirements.txt               # Dependencias con versiones explícitas para despliegue
└── README.md                      # Documentación técnica y guía de operación
```

### Descripción de Módulos Principales

1. **`src/indicators.py`**: Calcula de forma vectorizada Medias Móviles (`SMA`, `EMA`), Bandas de Bollinger (`MB`, `UB`, `LB`, `Bandwidth`, `%B` con desviación poblacional `ddof=0`), Oscilador Estocástico (`%K`, `%D`), On-Balance Volume (`OBV` y medias propias), `MACD` (`12, 26, 9`), `ADX / DMI` y `RSI` (ambos con suavizado recursivo de Wilder $\alpha = 1/n$), además de `Parabolic SAR` iterativo.
2. **`src/strategies.py`**: Transforma eventos discretos de cruce en estados sostenidos de cartera mediante propagación `ffill()`, convirtiendo toda postura vendedora (`-1.0`) en liquidez o efectivo (`0.0`) bajo mandato *Long-Only*. Incluye 24 estrategias individuales y 3 ensambles ortogonales (`EMA 50 + MACD`, `Bollinger + RSI` y `ADX > 25 + EMA 50 + Estocástico`).
3. **`src/backtester.py`**: Evalúa cada estrategia frente al *benchmark* pasivo **Buy & Hold (Mercado)** aplicando obligatoriamente `.shift(1)` sobre el vector de posición para erradicar el *Look-Ahead Bias*. Calcula cuatro métricas estandarizadas: **Retorno Total (%)**, **Volatilidad Anualizada (%)**, **Max Drawdown (%)** y **Sharpe Ratio** ($\sqrt{252}$, $r_f = 0$).
4. **`src/scanner.py`**: Descarga una ventana de 6 meses, limpia el periodo de calentamiento (*warm-up* / `dropna`) y emite diagnósticos individuales junto con el `Mandato_Global_Sugerido` (priorizando alerta de compresión extrema cuando el *Bandwidth* de Bollinger cae debajo de su percentil 20 histórico).
5. **`app.py`**: Terminal visual estructurada en barra lateral parametrizable y **3 pestañas**:
   * **📈 Pestaña 1 — Análisis Gráfico:** Tarjetas KPI del escáner automatizado + gráfico interactivo multipanel de velas japonesas, superposiciones y osciladores sincronizados.
   * **📋 Pestaña 2 — Desglose Técnico:** Auditoría en tiempo real de las 24 estrategias individuales y las 3 estrategias conjuntas de sinergia cuantitativa.
   * **⚙️ Pestaña 3 — Evaluación y Backtesting:** Simulación visual de entradas/salidas, evolución de capital en Base 1.0 contra *Buy & Hold* y tabla comparativa de desempeño.

---

## ⚙️ Instalación y Ejecución Local

### 1. Clonar el repositorio
```bash
git clone [https://github.com/tu-usuario/finanzas-bursatiles.git]
cd finanzas-bursatiles
```

### 2. Crear entorno virtual e instalar dependencias
```bash
python -m venv venv

# En Windows:
venv\Scripts\activate
# En macOS / Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Ejecutar manualmente el escáner de mercado (opcional)
Para actualizar localmente `data/latest_market_scan.json` y `data/signals_log.csv`:
```bash
python src/scanner.py
```

### 4. Iniciar la aplicación interactiva en Streamlit
```bash
streamlit run app.py
```
La terminal abrirá automáticamente en tu navegador local en `http://localhost:8501`.

---

## 🤖 Automatización CI/CD (GitHub Actions)

El flujo de trabajo `.github/workflows/scanner.yml` aprovisiona automáticamente un contenedor Ubuntu con Python, instala las librerías de `requirements.txt`, ejecuta `src/scanner.py` y realiza *commit & push* automático de los archivos actualizados dentro de `data/`, garantizando que la aplicación en Streamlit Cloud disponga siempre de diagnósticos vigentes sin intervención manual.

---

## ⚠️ Aviso Legal (Disclaimer)

Este software tiene fines estrictamente académicos y de investigación cuantitativa. Las simulaciones históricas no descuentan comisiones de corretaje, impuestos ni deslizamiento (*slippage*), y los rendimientos pasados no garantizan resultados futuros. Ninguna señal emitida por la plataforma constituye una recomendación financiera personalizada de compra o venta de valores.
