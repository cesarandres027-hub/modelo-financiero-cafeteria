# ☕ Modelo Financiero Paramétrico para Evaluación de Negocio — Case Study

> Modelo de **evaluación financiera** generado programáticamente con **Python + openpyxl**, que proyecta el flujo de caja de una cafetería temática y calcula su viabilidad (VAN, TIR, payback) bajo distintos escenarios. Une la mirada de **Ingeniería Comercial** con la **automatización en Python**.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![openpyxl](https://img.shields.io/badge/openpyxl-Excel-217346?logo=microsoftexcel&logoColor=white)
![Tipo](https://img.shields.io/badge/Tipo-Case%20Study-purple)
![Finanzas](https://img.shields.io/badge/Análisis-VAN%20·%20TIR%20·%20Payback-success)

> 📌 **Repositorio de tipo *case study*.** Documenta la metodología y los resultados del modelo; el generador completo no se publica. Los parámetros son **genéricos e ilustrativos** (no hay datos privados reales).

---

## 🎯 El problema

Antes de invertir en un negocio físico hay que responder una pregunta dura: **¿es rentable y en cuánto tiempo se recupera la inversión?** Hacerlo a mano en Excel es lento y frágil. Este proyecto **genera el modelo financiero completo por código**, de forma reproducible y con escenarios comparables.

## 💡 La solución

Un script en Python (`openpyxl`) que construye un libro Excel de **~14 hojas** y **+2.000 fórmulas vivas**, evaluando dos rutas de inversión:

- **Escenario "pelado"** — construir el local desde cero.
- **Escenario "derecho a llave"** — tomar un local ya operativo con permisos.

```mermaid
flowchart LR
    A["Parámetros de negocio<br/>(inputs editables)"] --> B["Generador Python<br/>(openpyxl)"]
    B --> C[("📗 Workbook Excel<br/>~14 hojas · +2.000 fórmulas")]
    C --> D["Inversión inicial"]
    C --> E["Proyección de ingresos"]
    C --> F["Flujo de caja 24 / 36 meses"]
    D & E & F --> G["KPIs<br/>VAN · TIR · Payback · ROI · EBITDA"]
    G --> H["Análisis de escenarios<br/>pesimista · conservador · optimista"]

    style A fill:#DBEAFE,stroke:#2563EB
    style C fill:#FEF3C7,stroke:#D97706
    style G fill:#DCFCE7,stroke:#16A34A
    style H fill:#1A3557,color:#fff
```

## 🧮 Qué modela

| Bloque | Contenido |
|---|---|
| **Inputs** | Parámetros editables: precios, ticket promedio, costos, arriendo, dotación, inversión |
| **Inversión** | CAPEX inicial desglosado por ítem |
| **Ingresos** | Proyección por flujo de clientes y ticket promedio |
| **Flujo de caja** | Proyecciones mensuales a **24 y 36 meses** |
| **Tributario** | IVA débito/crédito, impuesto a la renta (régimen Pro Pyme), cuotas de préstamo |
| **KPIs** | **VAN, TIR, payback, ROI, margen EBITDA**, punto de equilibrio |
| **Escenarios** | Sensibilidad: pesimista / conservador / optimista |
| **Gráficos** | Visualización del flujo acumulado y break-even |

## 📈 Capacidades analíticas

- **Cascada de cálculo** completa: de parámetros → inversión → ingresos → flujo → KPIs.
- **Análisis de sensibilidad** y comparación de escenarios sobre los mismos supuestos.
- **Punto de equilibrio**: en qué mes el flujo acumulado se vuelve positivo.
- **Generación reproducible**: cambiar un parámetro regenera todo el modelo sin errores manuales.

## 🛠️ Stack técnico

- **Python 3.10+** — lógica de generación
- **openpyxl** — construcción del workbook con fórmulas nativas de Excel
- **Modelado financiero** — VAN/TIR, flujo de caja descontado, tributación chilena (Pro Pyme)

## 🔍 Qué demuestra este proyecto

- **Modelado financiero sólido** (VAN, TIR, payback, EBITDA) aplicado a una decisión real.
- **Automatización de un entregable de negocio** (Excel) mediante código reproducible.
- **Pensamiento de escenarios** y análisis de sensibilidad — núcleo del trabajo de un analista.
- Puente entre el perfil de **Ingeniero Comercial** y las **herramientas de datos**.

---

*Case study de un proyecto personal de **César Vergara** — Analista de Datos · BI & Automatización. Parámetros ilustrativos; sin datos privados.*
