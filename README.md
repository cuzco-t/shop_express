# ShopExpress: Predicción de compra con Regresión Logística

## 📑 Índice
- [Contexto y problema de negocio](#-contexto-y-problema-de-negocio)
- [Objetivos del análisis](#-objetivos-del-análisis)
- [Metodología](#-metodología)
- [Resultados](#-resultados)
- [Recomendaciones de negocio](#-recomendaciones-de-negocio)
- [Conclusión](#-conclusión)
- [Estructura del repositorio](#-estructura-del-repositorio)

---

## 📈 Contexto y problema de negocio

ShopExpress es una tienda en línea de productos tecnológicos que recibe **500,000 visitantes mensuales**. Sin embargo, solo el **15%** de ellos completa una compra, mientras que el **85%** abandona el sitio sin convertir. Esta baja tasa de conversión genera:

- Pérdidas estimadas en **$2.5 millones mensuales** en ventas potenciales.
- Alto costo de adquisición de clientes (CAC) sin retorno.
- Inversión ineficiente en marketing digital.
- Desconocimiento de los factores que predicen la compra.

La pregunta central del negocio es:  
**¿Qué factores del comportamiento de navegación del usuario predicen si realizará o no una compra en ShopExpress?**

## 🎯 Objetivos del análisis

1. Construir un modelo de regresión logística (LOGIT) que estime la probabilidad de compra de un visitante.
2. Identificar estadísticamente las variables de navegación que influyen significativamente en la conversión.
3. Proponer acciones basadas en datos para incrementar la tasa de conversión y reducir las pérdidas.

## 🔍 Metodología

Se utilizó un enfoque cuantitativo con modelado estadístico inferencial:

1. **Preparación de datos**: Carga del archivo CSV, conversión de la variable `uso_cupon` a numérica (1=Sí, 0=No), verificación del balanceo de clases (ratio 0.59, aceptable).
2. **Modelo inicial**: Regresión logística con todas las variables independientes: `tiempo_sitio_min`, `paginas_vistas`, `productos_carrito`, `visitas_previas`, `uso_cupon`.
3. **Selección de variables significativas**: Se eliminaron las variables con p-valor > 0.05 (`visitas_previas` y `uso_cupon`), obteniendo un modelo final con:
   - `tiempo_sitio_min`
   - `paginas_vistas`
   - `productos_carrito`
4. **Evaluación del modelo**: Se utilizó el 20% de los datos como prueba, umbral de clasificación 0.5, y se calcularon métricas de rendimiento (matriz de confusión, accuracy, precisión, recall, F1-score, curva ROC y AUC).

## 📊 Resultados

### Variables significativas

El modelo final (Pseudo R² = 0.248) indica que las variables con mayor impacto estadísticamente significativo en la probabilidad de compra son:

- **Tiempo en el sitio (minutos)**: Odds Ratio = 1.06 → cada minuto adicional aumenta los odds de compra en un 6%.
- **Páginas vistas**: Odds Ratio = 1.13 → cada página adicional aumenta los odds en un 13%.
- **Productos en el carrito**: Odds Ratio = 1.48 → cada producto adicional aumenta los odds en un 48%.

### Capacidad predictiva

- **Accuracy**: 66% (el modelo acierta en dos tercios de los casos).
- **Recall**: 80.6% (identifica correctamente a la mayoría de los compradores).
- **Precisión**: 69.4% (de los predichos como compradores, el 69% realmente compran).
- **F1-Score**: 0.746 (buen equilibrio entre precisión y recall).
- **AUC**: 0.61 (capacidad discriminativa moderada, mejor para detectar compradores que no compradores).

### Escenarios de mejora

Con los valores promedio actuales de los clientes:
- Tiempo en sitio: **22.96 min**
- Páginas vistas: **12.71**
- Productos en carrito: **3.24**

El modelo estima una probabilidad de compra del **68.2%** para el cliente promedio.

**Escenarios optimizados:**
- Si el tiempo promedio aumenta a **33.66 min**, la probabilidad de compra alcanza el **80%**.
- Si las páginas vistas promedio aumentan a **17.65**, la probabilidad también llega al **80%**.
- Si se logra que el cliente tenga **7 productos en el carrito** (con los tiempos y páginas actuales), la probabilidad se eleva al **90%**.

## 💡 Recomendaciones de negocio

1. **Incrementar productos en el carrito**: El equipo de marketing debe diseñar promociones, descuentos por volumen o paquetes de productos que incentiven a los clientes a agregar más artículos. Con 7 productos en el carrito, la probabilidad de compra podría alcanzar el 90%.

2. **Mejorar la experiencia de usuario (UX)**: Optimizar la navegación del sitio, agregar reseñas, videos e información complementaria para aumentar el tiempo de permanencia. Subir el tiempo promedio de 22.96 a 33.66 minutos podría llevar la probabilidad de compra al 80%.

3. **Aumentar la exploración de productos**: Implementar carruseles de “Productos similares” o “Otros usuarios también vieron” para incentivar más visitas a páginas. Incrementar las páginas vistas de 12.71 a 17.65 también elevaría la probabilidad al 80%.

## ✅ Conclusión

El modelo, aunque con limitaciones en su capacidad predictiva global (Pseudo R² = 0.248), proporciona información valiosa sobre los factores que impulsan la conversión. Las estrategias enfocadas en retener al usuario y fomentar la exploración de productos pueden recuperar parte de los $2.5 millones perdidos mensualmente. Se recomienda implementar las acciones sugeridas y, paralelamente, desarrollar un nuevo estudio que incluya más variables (como datos demográficos, fuente de tráfico, historial de compras) para mejorar la precisión predictiva.

## 📁 Estructura del repositorio

La organización del proyecto es la siguiente:
```
├── data/
│ └── raw/
│ └── datos_ecommerce_conversion.csv # Datos originales
├── notebooks/
│ └── main.ipynb # Jupyter Notebook con todo el análisis
├── src/ # (vacío, reservado para futuros scripts)
├── datos_ecommerce_conversion.pdf # Descripción del contexto gerencial
├── final_report.pdf # Informe final del análisis
├── README.md # Este archivo
└── requirements.txt # Dependencias del proyecto
```