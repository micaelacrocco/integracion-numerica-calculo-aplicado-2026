# Comparación de Métodos de Integración Numérica
### Aproximación de $\pi$ mediante Integración Numérica - Proyecto de Cálculo Aplicado

Este repositorio contiene el desarrollo práctico y experimental del proyecto de integración numérica para la aproximación del valor teórico de $\pi$, basado en la función:

$$\int_{-1}^{1} f(x) \, dx = \int_{-1}^{1} 2\sqrt{1-x^2} \, dx = \pi$$

El objetivo principal es explorar empíricamente la teoría de Riemann, analizando la convergencia, el impacto geométrico de las particiones y la eficiencia de diferentes enfoques algorítmicos (incluyendo un modelo probabilístico) mediante simulaciones digitales en Python.

---

## 👥 Autores
* **Gaspar Lamas**
* **Iván Lomando**
* **Micaela Crocco**

**Docentes:** Martín Perciante - Candido de Oliveira 
**Institución:** Universidad Católica del Uruguay (UCU) - Facultad de Ingeniería y Tecnología  
**Fecha:** 16 de mayo de 2026

---

## 📂 Estructura del Repositorio

El código está modularizado en cuatro Jupyter Notebooks independientes que corresponden estrictamente a las secciones del informe académico:

1. **`01_convergencia_sumas_inf_sup.ipynb`**: Implementación de las sumas de Riemann inferiores y superiores sobre particiones equiespaciadas. 
2. **`02_influencia_particion.ipynb`**: Análisis del comportamiento de la aproximación variando la distribución geométrica de los puntos en el dominio. 
3. **`03_comparación_metodos.ipynb`**: Estudio comparativo de rendimiento sobre una misma base equiespaciada utilizando tres métodos geométricos: Rectángulos tradicionales, Regla del Trapecio y Regla del Punto Medio.
4. **`04_integracion_montecarlo.ipynb`**: Enfoque probabilístico utilizando generación de números aleatorios bidimensionales para estimar el área bajo la curva por densidad de puntos (Método de Montecarlo).

---

## 🚀 Instrucciones de Ejecución

Cada uno de los cuadernos es completamente **autónomo y autodocumentado**. 

### Requisitos previos
Para ejecutar los experimentos visuales es necesario contar con la librería `matplotlib`. 

### Ejecución directa (Zero-Setup)
No necesitas instalar dependencias de forma externa en tu terminal. Pensando en la portabilidad, **el primer bloque de código de cada notebook verifica de manera automática tu entorno**:
* Si detecta que te falta alguna librería (como `matplotlib`), el script la descargará e instalará de forma silenciosa directamente en el kernel actual de Jupyter.
* Si ya la tenés instalada, continuará con la ejecución de inmediato sin alterar tu sistema.

**Pasos:**
1. Cloná o descargá este repositorio.
2. Abrí el entorno de Jupyter Notebook o JupyterLab.
3. Entrá a cualquiera de los archivos `.ipynb`.
4. Seleccioná **"Run All Cells"** (Ejecutar todas las celdas) para procesar las funciones matemáticas, desplegar las tablas comparativas y renderizar los gráficos incrustados dinámicamente.