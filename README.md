# 🧭 Diagnóstico Integral del Líder Digital — MRPD 2.0

Herramienta interactiva de autodiagnóstico para profesionales y líderes, basada en el **MRPD 2.0 (Modelo de Reinvención Personal en la Era de la IA)**, creado por **Juan Carlos Alzate García** — ExO Coach Certificado, ExO Mindset Award Latinoamérica.

Aplicación standalone en HTML/CSS/JS — sin backend, sin build step, lista para desplegar en Vercel, Netlify o GitHub Pages.

---

## 📋 Descripción

Esta herramienta evalúa el nivel de madurez digital y de adopción de IA de cualquier profesional a través de **15 preguntas** distribuidas en los **5 pilares del MRPD 2.0**, y entrega:

- Un **score global** de madurez (0–100)
- Un **nivel de evolución** (Despertar → Experimentación → Expansión → Exponencial)
- Un **nivel de integración con IA** (Asistente → Amplificador → Co-creador)
- Un **diagnóstico detallado por pilar**, con 3 sub-dimensiones cada uno
- Un **radar visual** (Chart.js) del perfil completo
- Una **guía de adopción de herramientas de IA** personalizada por pilar
- Un **Roadmap de 90 días**, generado dinámicamente según las brechas detectadas
- Un **informe descargable** en HTML, listo para imprimir o convertir a PDF

El diagnóstico está diseñado como herramienta de **generación de demanda orgánica**: la experiencia misma comunica el valor de la metodología y abre la puerta a procesos de consultoría y capacitación, sin necesidad de venta explícita.

---

## 🏛️ Modelo MRPD 2.0 — Los 5 Pilares

| Pilar | Nombre | Enfoque |
|---|---|---|
| 01 | 🧭 Propósito con Claridad Aumentada | El norte que guía qué vale la pena aprender y construir |
| 02 | 🔍 Abundancia IA de Recursos | Del ruido de información a la señal de conocimiento relevante |
| 03 | ⚡ Aprendizaje Aumentado con IA | Aprender más rápido, más profundo y más transferible |
| 04 | 💡 Síntesis Activa con IA | Del conocimiento absorbido al valor creado y externalizado |
| 05 | 🚀 Exponencialidad e Impacto a Escala | Multiplicar el impacto cuando los pilares anteriores están activos |

> **Principio rector:** el orden de los pilares no es sugerido — es obligatorio. No se puede escalar sin haber sintetizado. No se puede sintetizar sin haber aprendido. No se puede aprender con eficiencia sin tener claro el propósito.

La IA actúa como **co-piloto transversal**, presente desde el diagnóstico de propósito (Pilar 01) hasta la distribución de impacto (Pilar 05) — no como un módulo aislado.

---

## 🔬 Respaldo metodológico

Cada pregunta del diagnóstico está enriquecida con fuentes académicas y de investigación reconocidas:

- **Foro Económico Mundial (WEF)** — Future of Jobs Report 2025
- **McKinsey Global Institute** — 2024
- **MIT CISR** (Center for Information Systems Research)
- **Gartner** — 2025
- **Hermann Ebbinghaus** — Curva del Olvido
- **Nestojko et al.** — Efecto Protégé
- **Simon Sinek** — Golden Circle
- **Gallup CliftonStrengths**
- **Herbert Simon** (Premio Nobel de Economía)
- **David Kolb** — Aprendizaje Experiencial
- **Salim Ismail** — Exponential Organizations 2.0
- **Tiago Forte** — Building a Second Brain
- **MIEDE X 2.0 y MRPD 2.0** — Juan Carlos Alzate García

---

## 🛠️ Stack técnico

- **HTML5 + CSS3** puro (sin frameworks de build)
- **JavaScript Vanilla** (sin dependencias de bundling)
- **Chart.js 4.4** vía CDN — visualización radar
- **Google Fonts**: Playfair Display + DM Sans
- **localStorage** — autosave de datos del usuario y resultados (sin backend)
- Diseño responsive (mobile-first en breakpoints clave)

No requiere instalación, `npm install`, ni servidor — es un único archivo HTML autocontenido.

---

## 🚀 Despliegue

### Opción 1 — GitHub Pages
```bash
git clone https://github.com/tu-usuario/diagnostico-lider-digital-mrpd2.git
cd diagnostico-lider-digital-mrpd2
```
1. Renombra el archivo principal a `index.html` (o configura GitHub Pages para servirlo directamente).
2. Ve a **Settings → Pages** en el repositorio.
3. Selecciona la rama `main` y la carpeta raíz (`/`).
4. La herramienta quedará disponible en `https://tu-usuario.github.io/diagnostico-lider-digital-mrpd2/`.

### Opción 2 — Vercel (recomendado para auto-redeploy)
1. Conecta este repositorio a [Vercel](https://vercel.com).
2. Vercel detecta el HTML estático automáticamente — no requiere configuración de build.
3. Cada `git push` a `main` redespliega automáticamente.

### Opción 3 — Netlify
Arrastra el archivo `.html` directamente al panel de Netlify Drop, o conecta el repositorio para despliegue continuo.

---

## 📁 Estructura del repositorio

```
diagnostico-lider-digital-mrpd2/
├── index.html          # Aplicación completa (HTML + CSS + JS embebido)
├── README.md           # Este archivo
└── LICENSE             # (opcional, según preferencia de licenciamiento)
```

> La aplicación es un archivo único autocontenido. No hay assets externos salvo Google Fonts y Chart.js, cargados vía CDN.

---

## 🧩 Funcionalidades clave

- ✅ Formulario de registro (nombre, email, empresa, sector, rol) con validación básica
- ✅ Navegación pregunta por pregunta con barra de progreso e indicadores por pilar
- ✅ Validación: no permite avanzar sin responder
- ✅ Botón "Anterior" para revisar/corregir respuestas
- ✅ Cálculo dinámico de score por pilar y score global
- ✅ Detección automática del nivel de integración IA (basado en Pilares 02 y 03)
- ✅ Roadmap de 90 días que se adapta a las 2 brechas más críticas detectadas
- ✅ Exportación de informe en HTML (compatible con impresión a PDF desde el navegador)
- ✅ Diseño fondo blanco, tipografía legible, navegación clara (accesibilidad visual)
- ✅ 100% responsive — funciona en desktop, tablet y móvil

---

## 🔮 Roadmap del proyecto (mejoras futuras)

- [ ] Integración con Google Sheets para captura automática de leads (registro → fila en hoja de cálculo)
- [ ] Exportación nativa a PDF (jsPDF) en lugar de HTML descargable
- [ ] Panel de administración para visualizar agregados de todos los diagnósticos completados
- [ ] Versión empresarial conectada al diagnóstico organizacional MIEDE X 2.0
- [ ] Multi-idioma (EN/PT) para expansión más allá de Latinoamérica

---

## 👤 Autor y créditos

**Juan Carlos Alzate García**
ExO Coach Certificado · ExO Mindset Award Latinoamérica
30 años transformando organizaciones y líderes en LATAM
Creador del **MIEDE X 2.0** y el **MRPD 2.0**

**Transformación ExO** · MRPD 2.0 © 2026
*70% Personas & Propósito · 25% Metodología & Proceso · 5% Tecnología · IA Transversal*

---

## 📄 Licencia

Este proyecto y la metodología MRPD 2.0 son propiedad intelectual de Juan Carlos Alzate García. El uso, adaptación o distribución del contenido metodológico requiere autorización expresa. El código fuente puede licenciarse según se determine para este repositorio (ej. MIT para el código, derechos reservados para el contenido metodológico).
