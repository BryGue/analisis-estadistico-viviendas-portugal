# analisis-estadistico-viviendas-portugal

# Análisis estadístico de los factores asociados al precio de viviendas en Portugal

Estudio estadístico descriptivo e inferencial sobre **26,056 viviendas ofertadas en Portugal** (`portugal_listings_clean.csv`) con el objetivo de identificar, cuantificar y modelar los factores estructurales, energéticos, de equipamiento y geográficos asociados al precio anunciado en el mercado inmobiliario.

> Proyecto desarrollado originalmente en el marco de **Estadística II (ESPOL)** y adaptado para portafolio personal.

Enlace fuente original: [Real Estate Listings in Portugal](https://www.kaggle.com/datasets/luvathoms/portugal-real-estate-2024)

[**Leer el informe técnico completo (PDF)**](./informe_viviendas_portugal.pdf)

## Resumen del proyecto

El mercado inmobiliario portugués presenta una marcada dispersión de precios impulsada por la ubicación, la eficiencia energética y las comodidades de cada propiedad. En este proyecto se recorre el flujo completo de un análisis estadístico aplicado:

1. **Preparación y limpieza de datos:** Tratamiento de valores faltantes (`NumberOfWC`: 6,652 registros ausentes imputados como 0) y clasificación de variables cuantitativas y categóricas.
2. **Análisis Exploratorio de Datos (EDA):** Estadísticos descriptivos, distribuciones empíricas, comparación entre escala original y transformación logarítmica, matriz de correlaciones de Pearson y análisis bivariado.
3. **Inferencia estadística:** Pruebas *t* para características binarias, ANOVA de un factor y comparaciones múltiples de Tukey.
4. **Modelado predictivo:** Regresión lineal múltiple por Mínimos Cuadrados Ordinarios (MCO) sobre `ln(Price)`.
5. **Validación de supuestos:** Evaluación de linealidad, normalidad, homocedasticidad, independencia por diseño y multicolinealidad.
---

## Principales hallazgos

### 1. Distribución del precio y transformación logarítmica
* **Escala original (`Price`):** Media de **452,152.81 €** (DE: 664,819.85 €) frente a una mediana de **285,000.00 €**, con rango entre **1,500 €** y **19,900,000 €** y una fuerte asimetría positiva (**7.37**) por propiedades de lujo.
* **Escala logarítmica (`ln(Price)`):** Redujo la asimetría a **-0.20** (mediana de 12.56), estabilizando la varianza para el modelado paramétrico.

### 2. Correlaciones lineales (Pearson)
Calculadas frente al precio en su escala monetaria original:
* **Baños:** r = 0.54
* **Dormitorios:** r = 0.33
* **Año de construcción:** r = 0.32
* **Área habitable (`LivingArea`):** r = 0.19
* **Área total (`TotalArea`):** r = 0.02 (distorsionada por terrenos rústicos frente a inmuebles urbanos)
* Los cruces internos entre predictores se mantienen por debajo de 0.60 (máximo: r = 0.55 entre baños y dormitorios).

### 3. Disparidad geográfica y eficiencia energética
* **Concentración de oferta:** Los 10 distritos principales concentran el **83.93%** de las publicaciones, encabezados por Lisboa (16.52%), Porto (12.51%), Braga (10.75%) y Setúbal (7.54%).
* **ANOVA por distrito:** Diferencias altamente significativas (F = 556.34, $`p < 2.2  \times 10^{-16}`$). Según **Tukey**, los promedios más altos corresponden a **Lisboa** (923,040.6 €), **Faro** (906,712.1 €), **Setúbal** (677,772.1 €) y **Porto** (449,201.2 €).
* **Certificación energética:** Diferencias significativas entre categorías (F = 1358, $`p < 2.2 \times 10^{-16}`$), lideradas por las viviendas con calificación **A** y **A+**.

### 4. Impacto del equipamiento (Pruebas *t*)
Todas las comodidades evaluadas presentan diferencias estadísticamente significativas en el precio medio:

| Característica | Disponibilidad | Mediana Con Eq. | Mediana Sin Eq. | Estadístico *t* |
| :--- | :---: | :---: | :---: | :---: |
| Garaje (`Garage`) | 39.28% | 405,000 € | 180,000 € | -28.425 |
| Estacionamiento (`Parking`) | 37.80% | 359,950 € | 246,500 € | -19.852 |
| Cargador eléctrico (`EV`) | 11.01% | 595,000 € | 255,000 € | -23.949 |
| Ascensor (`Elevator`) | 1.15% | 1,195,000 € | 282,500 € | -9.6897 |

### 5. Modelo de regresión lineal múltiple
```math
\begin{aligned}
\ln(\text{Price}_i) =&\ \beta_0 + \beta_1 \text{LivingArea}_i + \beta_2 \text{EV}_i + \beta_3 \text{Bedrooms}_i + \beta_4 \text{Bathrooms}_i + \beta_5 \text{Year}_i \\
&+ \beta_6 \text{Parking}_i + \beta_7 \text{Garage}_i + \beta_8 \text{Elevator}_i + \beta_9 \text{District}_i + \beta_{10} \text{EnergyCertificate}_i + \epsilon_i
\end{aligned}
```

* **Ajuste global:** $`R^2 = \mathbf{0.739}`$ ($`R^2_{\text{ajustado}} = 0.7385`$), $`F = 1712`$, $`p < 2.2 \times 10^{-16}`$.
* **Efecto porcentual aproximado** ($`100(e^{\beta}-1)`$):

| Variable | $\beta$ | Valor-*p* | Efecto estimado ($\Delta\%$) |
| :--- | :---: | :---: | :---: |
| `LivingArea` (por m²) | 0.0002 | < 0.001 | +0.02% |
| `ConstructionYear` (por año) | 0.0062 | < 0.001 | +0.62% |
| `NumberOfBedrooms` | 0.0975 | < 0.001 | +10.24% |
| `ElectricCarsCharging` | 0.1244 | < 0.001 | +13.25% |
| `NumberOfBathrooms` | 0.1767 | < 0.001 | +19.33% |
| `Parking` | 0.2238 | < 0.001 | +25.08% |
| `Garage` | 0.2625 | < 0.001 | +30.01% |
| `Elevator` | 0.2868 | < 0.001 | +33.21% |

* **Diagnóstico de supuestos:**
  * **Multicolinealidad (GVIF ajustado):** Valores entre **1.008 y 1.422** (sin problemas de colinealidad).
  * **Normalidad (Jarque-Bera):** $JB = 2575.9$, $p < 2.2 \times 10^{-16}$ (desviaciones en colas por heterogeneidad del mercado).
  * **Homocedasticidad (Breusch-Pagan):** $BP = 1675.7$, $p < 2.2 \times 10^{-16}$ (presencia de heterocedasticidad, coherente con el segmento de propiedades de lujo).

---

## Visualizaciones destacadas

![Panel EDA Portugal](graficos/eda_portugal_listings.png)
![Precio por Distrito](graficos/Precio_Distrito.png)
![Dispersión de Predictores](graficos/dispersion_predictores.png)

---

## Estructura del repositorio

```text
.
├── graficos/                        # Visualizaciones generadas en el EDA y modelado
│   ├── eda_portugal_listings.png
│   ├── dispersion_predictores.png
│   ├── dispersion_log_predictores.png
│   ├── Precio_Distrito.png
│   ├── p1.png ... p4.png
│   └── g1.png ... g4_log.png
├── portugal_listings_clean.csv      # Dataset limpio
├── script_EDA.R                     # Análisis exploratorio, tablas y gráficos
├── RegresionLinealEstadistica.R     # Modelo log-lineal, ANOVA y diagnóstico
└── README.md
