# Identidad visual

> **Estado: en definición.** El cliente compartió el isologo de la marca y el archivo ya está guardado en el repo (`brand/assets/logo.png`). Colores exactos (hex), tipografía y estilo fotográfico todavía no están confirmados formalmente — lo que sigue es lo que se puede leer directamente del isologo, más lo que falta para completar el sistema visual.

## Archivos

- **`brand/assets/logo.png`** — mockup de presentación original (placa metálica sobre pared), 2816×1536, RGBA. Referencia de marca, no un asset de producción (incluye fondo de pared).
- **`brand/assets/logo-circular.png`** — el isologo recortado en su círculo y con fondo transparente, 1430×1430, RGBA. Generado recortando y enmascarando `logo.png` (centro y radio del anillo medidos por análisis de píxeles, sin redibujar nada) — es una extracción exacta del render original, no una recreación. **Este es el archivo a usar en producción** (header, redes, cartelería) hasta contar con un vector real del cliente.
- *(Se probó primero un redibujo a mano en SVG — `logo.svg` — pero la ola y el panel no salían fieles al original; se descartó a favor del recorte real del PNG, que sí es 100% fiel.)*
- **`brand/Visual/LOGO FINAL 01.png`** — el cliente confirmó el mismo archivo que ya teníamos en `logo.png` (contenido idéntico), sin agregar una versión nueva.
- **`brand/Visual/Steel 02.png`** — otra pieza de marketing: el isologo grabado en arena, en un taller/obrador con perfiles de acero y planos de fondo. Refuerza el mismo mood (cálido, artesanal-técnico) — ver estilo fotográfico abajo.
- **`brand/Visual/Ejemplo de como los queremos mostrar IG.jpeg`** — referencia explícita del cliente de cómo quieren mostrar contenido en Instagram: planta técnica arriba + foto de estilo de vida abajo (fachada moderna de techo a dos aguas, revestimiento oscuro, luz de atardecer, entorno de dunas/pastizal). Ver sección de estilo fotográfico.
- **`brand/Modulo 45m2/`** y **`brand/Modulo 60m2/`** — bocetos, acuarela, renders de interior/exterior y (para 45 m²) el plano de arquitectura técnico por modelo. El plano de 45 m² confirma la distribución ya documentada en [[../knowledge/modelos-y-precios.md]] (1 habitación, baño, cocina, living-comedor integrado) — sin conflictos.

## Isologo

**Concepto:** un símbolo que combina dos lecturas en un mismo trazo — una estructura de perfiles verticales tipo Steel Framing (columnas/marco de una vivienda, con techo a dos aguas) que se transforma en una ola. Es una traducción visual directa del posicionamiento de marca: "Atlántico" (mar, origen costero) + "Steel" (sistema constructivo). Reforzado por [[../knowledge/empresa-resumen.md]] ("Nacimos frente al mar...").

**Formato:** isologo circular tipo sello/medalla (símbolo + nombre integrados en un círculo), pensado para funcionar como ícono de marca (redes sociales, sello, cartelería) además de como logo completo.

**Tipografía observada:**
- Nombre de marca ("ATLÁNTICO STEEL"): caja alta, sans-serif geométrica/moderna, peso bold.
- Tagline ("ARQUITECTURA MODULAR"): caja alta, sans-serif más liviana, con mayor tracking (espaciado entre letras), separada por guiones cortos (` - ARQUITECTURA MODULAR - `).
- *Nota:* la vista compartida es un render metálico 3D (mockup de presentación), no un archivo de fuente/vector — el nombre exacto de la tipografía todavía no está confirmado.

**Tratamiento mostrado:** acabado metálico plateado/acero cepillado sobre fondo oscuro (negro/gris carbón), a modo de mockup de presentación (logo tipo "placa metálica"). Esto confirma una dirección monocromática plata/gris + fondo oscuro como una aplicación válida de marca, pero no es la paleta de color plana de la marca (ver abajo).

## Paleta de colores

El cliente compartió una pieza de marketing (planta de arquitectura del modelo "Casa VLA Federico") con 3 swatches de color de marca en la esquina inferior derecha. Colores estimados visualmente a partir de esa imagen (no son valores hex exactos — pendiente confirmar con el cliente si existe una guía de marca con los códigos precisos):

| Swatch | Estimado | Uso aparente |
|---|---|---|
| 🟨 Crema / hueso | `~#E8E1D6` | Fondo, superficies claras, paredes/pisos en renders |
| 🟧 Terracota / tostado | `~#B08D6A` | Acento cálido — madera natural, mobiliario |
| 🟩 Verde oliva / salvia | `~#5C6B47` | Acento natural — plantas, detalles, refuerza "conectados con la naturaleza" |

**Nota:** son estimaciones a ojo desde una captura, no un sampling exacto de píxeles (no hay herramientas de procesamiento de imagen instaladas en este entorno). Si el cliente tiene el archivo de guía de marca o los códigos hex originales, reemplazar esta tabla por los valores exactos.

## Estilo visual observado (pieza de marketing)

La misma imagen (planta arquitectónica renderizada) muestra el lenguaje visual que la marca ya está usando en sus piezas:

- **Formato:** planta de arquitectura en vista superior, con cotas/medidas técnicas (estilo plano de arquitecto), combinada con render de interior amueblado — comunica simultáneamente precisión técnica y calidez habitable.
- **Paleta de render:** tonos neutros cálidos (crema, beige, madera clara) con acentos verdes (plantas) — coherente con los 3 swatches de marca de arriba.
- **Tipografía del título** ("CASA VLA FEDERICO"): caja alta, serif/semi-serif liviana con tracking amplio — más elegante y editorial que el sans-serif bold del isologo. A confirmar si conviven dos familias tipográficas (una para logo, otra para piezas de comunicación) o si se debe unificar.
- **Iconografía:** íconos de línea fina dentro de círculos (hoja, cubo, sol) acompañando textos cortos de beneficio ("Diseño modular", "Espacios integrados", "Luz natural") — un patrón reutilizable para la sección de propuesta de valor del sitio.
- **Mood general:** cálido, natural, minimalista-premium — consistente con el posicionamiento "premium accesible" y el storytelling de origen costero ya documentado en [[estrategia-de-marca.md]].

**Confirmado con `brand/Visual/Ejemplo de como los queremos mostrar IG.jpeg`:** el cliente definió explícitamente el formato de piezas para redes: planta técnica en la parte superior + foto de estilo de vida en la parte inferior (fachada con techo a dos aguas, revestimiento oscuro, luz cálida de atardecer, entorno natural). El techo a dos aguas de estas referencias es coherente con la silueta del isologo. Este formato es el patrón a replicar para contenido de Instagram/redes del cliente.

## Modelo detectado en la pieza — a confirmar

La planta muestra **"Casa VLA Federico"**, 1 módulo de 10.00 × 3.40 m (≈34 m²), con 2 dormitorios, baño, cocina y living-comedor integrado, más galería/deck exterior. Este tamaño **no coincide** con los dos modelos documentados en [[../knowledge/modelos-y-precios.md]] (45 m² y 60 m²).

Posibles explicaciones a confirmar con el cliente:
- Es un **proyecto personalizado** (nombre de cliente "Federico"), no un modelo de catálogo estándar — coherente con "contamos con distintas opciones para adaptarnos al presupuesto del cliente".
- Es un **modelo adicional** no incluido en el brief original, a sumar al catálogo.

No se agregó como tercer modelo en `knowledge/` hasta confirmar cuál de las dos opciones es correcta.

## Pendiente de definir

- [x] Archivo fuente del logo en el repo — `brand/assets/logo.png` (render/mockup en alta resolución).
- [x] PNG recortado y aislado con fondo transparente — `brand/assets/logo-circular.png`.
- [ ] Versión vectorial real (SVG/AI) — sigue pendiente del cliente/diseñador; lo actual es un recorte de raster de alta resolución, no un vector editable.
- [ ] Variantes del logo: versión horizontal/isotipo solo (sin el círculo), versión para fondo claro, versión monocromo simple (sin efecto metálico) para usos chicos (favicon, redes).
- [x] Paleta de colores de marca — 3 swatches recibidos (crema, terracota, verde oliva), valores hex **estimados**, pendiente confirmar exactos.
- [ ] Confirmación de tipografía real (nombre de fuente o la más parecida disponible en web fonts) — parecen convivir dos familias (sans-serif bold en el isologo, serif liviana en piezas de marketing).
- [x] Estilo fotográfico — referencia recibida en `brand/Visual/Ejemplo de como los queremos mostrar IG.jpeg` (planta + foto lifestyle, luz cálida de atardecer) y renders propios en `brand/Modulo 45m2/` y `brand/Modulo 60m2/`.
- [ ] Favicon derivado del isologo circular.
- [ ] Confirmar si "Casa VLA Federico" (34 m²) es un modelo de catálogo o un proyecto personalizado — ver sección arriba.

## Restricciones ya conocidas (de la estrategia de marca)

Cualquier decisión visual pendiente debería ser consistente con [[estrategia-de-marca.md]]:

- Posicionamiento **premium accesible** → el acabado metálico/plateado del logo ya comunica un nivel premium; evitar bajarlo con una paleta web "low cost", pero tampoco sobrecargar de dorado/lujo excesivo.
- Personalidad **moderna, técnica pero accesible** → coherente con la geometría limpia del símbolo (líneas rectas del marco + curva de la ola).
- Origen **"frente al mar"** → ya representado directamente en el símbolo (ola); refuerza que la paleta final probablemente deba incluir tonos costeros/náuticos junto con el gris acero del logo, a confirmar con el cliente.

## Siguiente paso

1. Pedir al cliente un vector real (SVG/AI) si existe — `logo-circular.png` cubre el uso inmediato (fondo transparente, alta resolución) pero no es editable como vector.
2. Definir con el cliente la paleta plana de colores para web (a partir de los tonos del logo: plata/gris acero + fondo oscuro, más los 3 swatches ya recibidos).
3. Actualizar `website/estructura-del-sitio.md` con la dirección visual confirmada antes de pasar a diseño de UI.
