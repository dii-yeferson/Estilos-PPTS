# Estilos de presentaciones

Biblioteca de skills para crear presentaciones profesionales, editables y adaptadas a cada audiencia. Los estilos son puntos de partida reutilizables: el contenido, las fuentes, la marca y las referencias visuales de cada encargo tienen prioridad.

## Uso rápido

1. Abre este repositorio en Codex o comparte su enlace con un agente compatible con Agent Skills.
2. Describe el tema, objetivo, audiencia, duración, idioma, formato de entrega y fuentes disponibles.
3. Nombra un estilo (por ejemplo, `$ppt-editorial-report`) o pide `$ppt-design` para recibir una recomendación.
4. Adjunta las imágenes de referencia y cualquier plantilla, logotipo o material obligatorio.
5. Indica si quieres `.pptx`, PDF u otro formato. Revisa la presentación final antes de distribuirla.

Ejemplo de solicitud:

> Usa `$ppt-data-storytelling` en este repositorio para crear una presentación editable de 12 diapositivas sobre [tema], dirigida a [audiencia]. Utiliza únicamente el informe adjunto, cita cada dato y entrega el `.pptx` en español.

## Skills disponibles

| Skill | Estilo | Ideal para |
|---|---|---|
| [`ppt-design`](.agents/skills/ppt-design/SKILL.md) | Dirección y selección de estilo | Encargos sin estilo definido; convierte el brief en una narrativa y elige un skill de la biblioteca. |
| [`ppt-editorial-report`](.agents/skills/ppt-editorial-report/SKILL.md) | Informe editorial | Economía, políticas públicas e informes con análisis y evidencia. |
| [`ppt-executive-briefing`](.agents/skills/ppt-executive-briefing/SKILL.md) | Resumen ejecutivo | Decisiones, avances, riesgos y recomendaciones para líderes. |
| [`ppt-strategy-consulting`](.agents/skills/ppt-strategy-consulting/SKILL.md) | Consultoría estratégica | Diagnósticos, opciones, casos de negocio y planes de acción. |
| [`ppt-data-storytelling`](.agents/skills/ppt-data-storytelling/SKILL.md) | Narrativa con datos | Resultados analíticos, indicadores, experimentos y tendencias. |
| [`ppt-scientific-research`](.agents/skills/ppt-scientific-research/SKILL.md) | Investigación científica | Método, resultados, limitaciones y conclusiones académicas. |
| [`ppt-educational-workshop`](.agents/skills/ppt-educational-workshop/SKILL.md) | Clase o taller | Enseñanza, capacitación y sesiones participativas. |
| [`ppt-product-launch`](.agents/skills/ppt-product-launch/SKILL.md) | Presentación de producto | Propuestas, productos digitales, casos de uso y lanzamientos. |
| [`ppt-photo-documentary`](.agents/skills/ppt-photo-documentary/SKILL.md) | Ensayo fotográfico | Historias de campo, impacto social, viajes y reportajes visuales. |
| [`ppt-minimalist-typographic`](.agents/skills/ppt-minimalist-typographic/SKILL.md) | Minimalismo tipográfico | Mensajes breves, manifiestos, charlas e ideas memorables. |
| [`ppt-dark-tech`](.agents/skills/ppt-dark-tech/SKILL.md) | Tecnología oscura | IA, ciberseguridad, ingeniería y demostraciones de tecnología. |

## Estructura

```text
.
├── .agents/skills/       # Skills descubribles por Codex en este repositorio
├── references/           # Reglas compartidas y catálogo de estilos
└── examples/             # Encargos de ejemplo y material de referencia
```

El ejemplo [`modelo-economico-peru-tecsup-2026`](examples/modelo-economico-peru-tecsup-2026/README.md) conserva un encargo académico completo, su brief y sus fotos acreditadas. Es material de referencia de un proyecto concreto, no una skill ni una plantilla universal. Las skills reutilizables están únicamente en `.agents/skills/`.

## Calidad y referencias

Lee [`references/presentation-quality.md`](references/presentation-quality.md) para los criterios comunes de narrativa, precisión, accesibilidad, fuentes y revisión. [`references/style-catalog.md`](references/style-catalog.md) resume cuándo elegir cada estilo. Añade las futuras referencias visuales a la carpeta del estilo correspondiente y actualiza su `SKILL.md` describiendo rasgos observables, sin depender de una imagen inaccesible.

Las skills siguen el formato abierto de Agent Skills: cada carpeta incluye `SKILL.md` con `name` y `description`; Codex puede descubrir las skills del repositorio desde `.agents/skills/`. Para sistematizar las capturas y ejemplos que se añadirán, sigue [`references/style-reference-intake.md`](references/style-reference-intake.md). Para usarlas en otro producto o agente, comprueba su método de instalación o empaquetado.
