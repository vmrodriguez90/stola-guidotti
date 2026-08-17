# Atlántico Steel — Documentación de marca y contenido

Este repositorio contiene la documentación base para construir el sitio web de **Atlántico Steel – Arquitectura Modular**, generada a partir del brief original del cliente (`knowledge/00-fuente-original.md`).

No es el sitio web en sí — es el material de referencia (hechos, voz de marca y borradores de copy) para diseñarlo y desarrollarlo.

## Estructura

- **`knowledge/`** — Información factual del negocio: propuesta de valor, sistema constructivo (Steel Framing), modelos y precios, zona de trabajo y plazos, y FAQ. Fuente de verdad para cualquier dato que aparezca en el sitio.
- **`brand/`** — Estrategia de marca: valores, personalidad, posicionamiento, voz y tono, mensajes clave/taglines. Incluye `identidad-visual.md`, marcado como **pendiente** (logo, colores, tipografía a definir por el cliente).
- **`website/`** — Estructura del sitio (`estructura-del-sitio.md`) y borradores de copy por página en `website/contenido/` (Home, Nosotros, Modelos, Proceso, FAQ, Contacto). `contacto.md` usa campos `[PLACEHOLDER]` pendientes de datos reales.

## Cómo se conectan los documentos

`knowledge/` (hechos) + `brand/` (voz y estrategia) → `website/contenido/` (copy final por página), siguiendo el mapa de `website/estructura-del-sitio.md`.

## Pendientes antes de construir el sitio

- [x] Logo recibido y aislado — `brand/assets/logo.png` (mockup original) y `brand/assets/logo-circular.png` (recorte real con fondo transparente, listo para producción) — ver `brand/identidad-visual.md`.
- [ ] Versión vectorial real (SVG/AI) del logo — sigue pendiente del cliente/diseñador.
- [x] Paleta de colores de marca recibida (crema, terracota, verde oliva) — valores hex **estimados**, pendiente confirmar exactos — ver `brand/identidad-visual.md`.
- [ ] Tipografía confirmada (parecen convivir dos familias: sans-serif del isologo + serif liviana de piezas de marketing).
- [ ] Confirmar si "Casa VLA Federico" (34 m²) es un modelo de catálogo nuevo o un proyecto personalizado — ver `brand/identidad-visual.md`.
- [x] Teléfonos de referentes y zona de atención — ver `website/contenido/contacto.md`.
- [ ] Email, redes sociales, horario de atención y razón social — ver `website/contenido/contacto.md`.
