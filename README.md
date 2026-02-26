# 🤖 KPMG · AI Maturity Diagnostic Tool

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/made%20with-HTML%20%7C%20CSS%20%7C%20JS-orange?style=flat-square" alt="Tech">
  <img src="https://img.shields.io/badge/Chart.js-4.4.1-ff6384?style=flat-square" alt="Chart.js">
</p>

<p align="center">
  Herramienta integral de diagnóstico 360° para evaluar el nivel de madurez en Inteligencia Artificial de organizaciones, departamentos o unidades de negocio.
</p>

---

## 🎯 ¿Qué es?

Una aplicación web (single-page, zero-backend) que permite a consultores y equipos internos realizar un diagnóstico completo del estado de adopción de IA en una organización, generando un informe profesional con puntuaciones, benchmarking sectorial y plan de acción.

## 🔬 Dimensiones de Análisis

| Dimensión | Qué evalúa |
|-----------|------------|
| **🎯 Estrategia** | Visión, liderazgo C-Suite, roadmap, alineación con negocio |
| **🗄️ Datos** | Calidad, accesibilidad, infraestructura cloud, data governance |
| **🤖 Tecnología** | Capacidades IA/ML, MLOps, stack, IA Generativa |
| **👥 Talento** | Equipo, formación, cultura de innovación, gestión del cambio |
| **⚖️ Gobernanza** | Políticas, EU AI Act, ética, privacidad, auditoría |
| **⚡ Operaciones** | Impacto real, ROI, escalabilidad, procesos de delivery |

## 📊 Tipos de Análisis (No solo cuestionarios)

- **Escalas de valoración** (1-5) con etiquetas descriptivas
- **Toggles de estado** (No / En desarrollo / Parcial / Completo)
- **Selección múltiple** (chips) para capacidades y herramientas
- **Sliders de porcentaje** para métricas cuantitativas
- **Matrices de madurez** técnica con radio buttons
- **Campos de texto** libre para contexto adicional
- **Análisis de inversión** y distribución de recursos
- **Evaluación de barreras** y desafíos

## 📈 Qué genera el informe

- **Puntuación global /100** con 5 niveles de madurez (Inicial → Visionario)
- **Gráfico radar** comparativo (organización vs. media del sector)
- **Benchmark sectorial** con tabla de posicionamiento
- **Análisis de riesgos** inteligente basado en las respuestas
- **8 recomendaciones priorizadas** (alta/media/baja) con tags de dimensión, plazo y esfuerzo
- **Índice de preparación** visual por área
- **Hoja de ruta a 18 meses** en 3 fases, adaptada al nivel detectado
- **Exportación** como imagen PNG de alta resolución

## 🚀 Cómo usar

### Opción 1: GitHub Pages (recomendado)
Simplemente accede a la URL de GitHub Pages de este repositorio.

### Opción 2: Local
```bash
git clone https://github.com/tu-usuario/kpmg-ai-diagnostic.git
cd kpmg-ai-diagnostic
open index.html
```

No requiere servidor, ni instalación, ni dependencias locales. Abre el archivo `index.html` en cualquier navegador moderno.

## 🏗️ Tecnologías

- **HTML5 / CSS3 / JavaScript** — Vanilla, sin frameworks
- **[Chart.js 4.4.1](https://www.chartjs.org/)** — Gráficos radar
- **[html2canvas 1.4.1](https://html2canvas.hertzen.com/)** — Exportación de informe
- **Google Fonts** — DM Sans + Fraunces

## 📂 Estructura del proyecto

```
kpmg-ai-diagnostic/
├── index.html          # Aplicación completa (single-file)
├── README.md           # Este archivo
├── LICENSE             # Licencia MIT
├── .gitignore          # Archivos ignorados
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Pages auto-deploy
```

## 🎨 Personalización

La aplicación usa CSS Custom Properties para facilitar la personalización:

```css
:root {
  --kpmg-blue: #00338D;      /* Color principal */
  --kpmg-cyan: #00A3E0;      /* Color secundario */
  --kpmg-navy: #0C1D3A;      /* Color oscuro */
  --surface: #F4F6FA;         /* Fondo general */
  --radius: 12px;             /* Border radius */
}
```

Para adaptar los **benchmarks sectoriales**, modifica la función `getSectorBenchmark()` en el JavaScript.

## 📱 Responsive

La herramienta funciona en desktop, tablet y móvil. Optimizada para presentaciones en pantalla grande.

## 🖨️ Impresión

Incluye estilos de impresión (`@media print`) para generar un documento limpio directamente desde el navegador.

## 📄 Licencia

[MIT License](LICENSE) — Uso libre con atribución.

---

<p align="center">
  <strong>Desarrollado para KPMG Advisory</strong><br>
  <em>Powered by NCompany · 2026</em>
</p>
