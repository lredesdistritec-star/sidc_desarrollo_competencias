# SIDC - Sistema Inteligente de Desarrollo de Competencias
> **Piloto de Mejoramiento Continuo — Redes Principal (v0.1)**  
> *"No buscamos evaluar para señalar. Buscamos conocer para acompañar, fortalecer y mejorar."*

---

## 📌 Visión General del Proyecto

El **SIDC (Sistema Inteligente de Desarrollo de Competencias)** es una metodología interactiva y un prototipo web de diagnóstico continuo diseñado para evaluar, acompañar y potenciar las habilidades del talento humano en **Distritec**.

A diferencia de las evaluaciones de desempeño tradicionales que califican de manera punitiva o estática, el SIDC implementa un **ciclo de mejoramiento continuo** fundamentado en casos situacionales reales de la operación diaria. En esta primera versión (**v0.1**), el piloto está enfocado en la sede **Redes Principal**, sentando las bases para escalar posteriormente a otras sedes y áreas estratégicas.

---

## 🚀 Principios y Filosofía

1. **Diagnóstico vs. Calificación**: La herramienta no clasifica al colaborador como "bueno" o "malo". Genera datos objetivos para que los líderes puedan brindar acompañamiento personalizado.
2. **Ciclo Dinámico de Evolución**: Representa un flujo constante de crecimiento:
   $$	ext{Diagnosticar} \longrightarrow 	ext{Identificar} \longrightarrow 	ext{Acompañar} \longrightarrow 	ext{Practicar} \longrightarrow 	ext{Medir} \longrightarrow 	ext{Evolucionar}$$
3. **Criterio Humano sobre el Algoritmo**: La plataforma analiza métricas y propone rutas, pero es el líder quien interpreta los resultados, añade retroalimentación cualitativa y gestiona el plan de desarrollo.
4. **Optimización de Recursos**: A través del *Dashboard Gerencial*, la empresa identifica brechas grupales reales, evitando capacitaciones genéricas y enfocando la inversión en necesidades críticas.

---

## 🎯 Las 6 Dimensiones de Competencias (Skills)

| # | Competencia | Descripción y Áreas de Enfoque |
|---|---|---|
| **01** | **Habilidad Comercial** | Aplicación del principio 5P (Perfilamiento, Propuesta, Objeciones, Negociación y Cierre). |
| **02** | **Comunicación y Experiencia** | Empatía, claridad narrativa, ortografía/redacción y atención digital efectiva. |
| **03** | **Procesos Operativos** | Manejo de reservas, inventarios, traslados intersedes, despachos y seguimiento. |
| **04** | **Dominio Tecnológico** | Uso eficiente de herramientas corporativas (SofIA, CRM, Fractal, etc.). |
| **05** | **Financiación y Seguridad** | Cumplimiento de Habeas Data, enrolamiento seguro, prevención del fraude y verificación de identidad. |
| **06** | **Resolución y Adaptabilidad** | Criterio operativo, priorización, toma de decisiones y manejo de imprevistos. |

---

## 💡 Tipos de Interacción y Evaluación

El piloto combina simulación técnica y práctica para garantizar un aprendizaje interactivo:

- **Tipo A — Selección Simple**: Conceptos directos o criterio inmediato.
- **Tipo B — Selección Múltiple**: Identificación de múltiples factores clave.
- **Tipo C — Casos Situacionales**: Escenarios reales simulados de la operación de Distritec.
- **Tipo D — Respuesta Abierta (Redacción)**: Evaluación de argumentación, empatía y técnica de ventas en canales escritos (ej. WhatsApp).
- **Tipo E — Ordenamiento de Procesos**: Secuenciación correcta de flujos operativos.
- **Tipo F — Decisión Rápida**: Priorización inmediata ante imprevistos.

> **SIDC enseña mientras diagnostica**: Al responder cada caso, la aplicación ofrece retroalimentación inmediata sobre los principios comerciales (ej. *Principio 5P*), reforzando el conocimiento en tiempo real.

---

## 🏗️ Arquitectura y Estructura del Prototipo (`index.html`)

El proyecto está desarrollado como una **Single Page Application (SPA)** ligera, rápida y responsive, utilizando estándares modernos de desarrollo web:

* **HTML5**: Estructura semántica dividida en pantallas activables (`#screen-home`, `#screen-register`, `#screen-quiz`, `#screen-result`, `#screen-dashboard`).
* **CSS3 Custom Properties**:
  * Paleta de colores basada en la identidad corporativa de **Distritec**:
    * **Verde Distritec** (`#4bd000`, `#7ee62a`): Progreso, llamadas a la acción, métricas consolidadas.
    * **Fondo Oscuro** (`#080b0d`, `#11161a`): Estética *tech-dashboard* limpia y profesional.
  * *Layouts* responsivos combinando CSS Grid y Flexbox.
* **JavaScript (ES6+)**:
  * Motor reactivo de renderizado de preguntas y cálculo probabilístico/ponderado de competencias.
  * Módulo de **Análisis Demostrativo de Redacción**: Algoritmo de procesamiento de texto local que analiza longitud, empatía, vocabulario de valor y llamadas al cierre (precursor para integración con modelos de IA/LLM).
* **Chart.js**: Renderizado de gráficos interactivos:
  * **Gráfico de Radar**: Visualización del *Mapa de Skills* individual.
  * **Gráfico de Barras**: Consolidado del *Dashboard Gerencial*.

---

## 📁 Estructura del Repositorio

```text
/
├── index.html              # Aplicación web completa (SPA: HTML, CSS y JS integrados)
├── .nojekyll               # Archivo para omitir el procesamiento de Jekyll en GitHub Pages
├── README.md               # Documentación general del proyecto
└── assets/                 # Recursos multimedia y estáticos
    └── distritec_logo.png  # Logotipo corporativo de Distritec
```

---

## 🛠️ Instalación y Uso Local

1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/lredesdistritec-star/estrategia_comercial_ps5.git
   cd estrategia_comercial_ps5
   ```

2. **Ejecución**:
   Al ser una SPA estática, no requiere servidor Node.js ni compilación de paquetes. Puedes abrir directamente `index.html` en cualquier navegador web moderno (Chrome, Edge, Firefox, Safari).

---

## 🌐 Despliegue en GitHub Pages

El proyecto está configurado para desplegarse de manera automática mediante GitHub Pages.

* **URL del sitio activo**: `https://lredesdistritec-star.github.io/estrategia_comercial_ps5/`
* **Notas de configuración**:
  * Cuenta con el archivo `.nojekyll` en la raíz para garantizar la correcta lectura de la carpeta `assets/` y archivos auxiliares.
  * Utiliza **rutas relativas** (`assets/logo.png` o `./assets/...`) para prevenir errores HTTP 404 en subdominios de GitHub.

---

## 📈 Hoja de Ruta (Roadmap) y Escalamiento

- [x] **Fase 1 (v0.1)**: Prototipo funcional SPA para **SIDC Comercial — Redes Principal**.
- [ ] **Fase 2**: Integración con backend (Node.js/Python + base de datos) para persistencia de resultados e integración con motor de Inteligencia Artificial para análisis semántico profundo de respuestas abiertas.
- [ ] **Fase 3**: Despliegue a nivel **Nacional** para todas las sedes comerciales.
- [ ] **Fase 4**: Adaptación conceptual a otras áreas organizacionales:
  * **SIDC Cartera**
  * **SIDC Logística**
  * **SIDC Servicio al Cliente**

---

## ✍️ Créditos y Autores

* **Líder del Proyecto**: Jehins Zambrano — *Líder Redes*
* **Organización**: Distritec S.A.S.
* **Versión**: 0.1 (Julio 2026)
