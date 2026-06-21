# Formulario Proyecto Ilustrador Narrativo
**Instituto de Diseño y Comunicación (IDC) — Lima, Perú**
Docente: Mg. Mario Quiroz | mquiroz@idc.edu.pe | Curso: Proyecto Ilustrador 2026

---

## Descripción

Aplicación web interactiva de una sola página (HTML/CSS/JS) para que los estudiantes construyan, documenten y envíen el perfil completo de su **personaje ilustrador narrativo**, diseñado para integrar una infografía educativa. El formulario guía al estudiante a través de 6 pasos secuenciales con validación, asistencia con IA y generación automática de informe PDF.

---

## Estructura del Formulario

El formulario está dividido en **6 pasos** accesibles mediante una barra de progreso superior:

| Paso | ID | Título | Descripción |
|------|----|--------|-------------|
| 1 | `step1` | Identidad del Personaje | Nombre, edad, referencias visuales (Garfield, Mafalda, Pantera Rosa, Simpson) |
| 2 | `step2` | Atributos Visuales | Paleta cromática por armonías narrativas, estilo gráfico, rasgos físicos |
| 3 | `step3` | Narrativa del Personaje | Descripción multidimensional (máx. 500 caracteres) con asistente de prompts IA |
| 4 | `step4` | 3.6 Acción, Conflicto y Función Narrativa | Motor dramático, función pedagógica, título e introducción de la infografía |
| 5 | `step5` | Fuentes, Créditos y Ética Académica | Bibliografía, créditos de imágenes, declaración de originalidad |
| 6 | `step6` | Revisión Final y Envío | Vista previa completa, generación de prompt, informe PDF, envío al docente |

---

## Sistema de Armonías Cromáticas (Paso 2)

El selector de color utiliza un flujo de **3 pasos interactivos** basado en teoría del color:

### ① Tono Emocional (9 opciones)
| Tono | Emoji | Color referencia |
|------|-------|-----------------|
| Aventura | ⚡ | Naranja |
| Ternura | 💕 | Rosa |
| Sabiduría | 🔮 | Púrpura |
| Esperanza | 🌱 | Verde |
| Misterio | 🌑 | Índigo |
| Humor | 😄 | Amarillo |
| Drama | 🎭 | Rojo |
| Ciencia | 🔬 | Cian |
| Naturaleza | 🌿 | Verde esmeralda |

### ② Estrategia de Armonía (3 por tono = 27 paletas)
Cada tono ofrece tres estrategias:
- **Complementaria** — máximo contraste, tensión visual
- **Análoga** — colores adyacentes, progresión emocional
- **Monocromática** — un solo matiz en múltiples luminosidades
- **Tríada** — tres colores equidistantes en el círculo cromático

### ③ Paleta Generada
4 swatches con nombre, código HEX, descripción semiótica y referencia a personajes icónicos que usan la misma estrategia.

---

## Paso 3.6 — Acción, Conflicto y Función Narrativa

Sección exclusiva con cuatro bloques temáticos:

### 🔥 Motivación y Conflicto
- Meta u objetivo principal *(obligatorio)*
- Obstáculo o conflicto central *(obligatorio)*
- Miedo o debilidad del personaje
- Frase o lema icónico *(obligatorio)*

### 🎬 Secuencia de Hechos
- Hecho desencadenante *(obligatorio)*
- Secuencia de acciones principales *(obligatorio)*
- Consecuencias o desenlace *(obligatorio)*
- Logros y fracasos

### ✋ Dimensión Sensorial y Expresiva
- Objetos o accesorios icónicos *(obligatorio)*
- Gustos, manías y rituales
- Voz o expresión característica
- Gestualidad y movimiento

### 📋 Función Pedagógica + Crédito de Autoría
- **Título de la Infografía** *(obligatorio)* — identifica la pieza completa
- **Introducción de la Infografía** *(obligatorio, máx. 400 caracteres)* — texto de apertura
- Público objetivo *(obligatorio)*
- Tema de la infografía *(obligatorio)*
- Mensaje o enseñanza central *(obligatorio)*
- Tipo de narración: narrativa / semi-narrativa / descriptiva
- Créditos de autoría: nombre, institución, curso, año, correo, versión

---

## Funcionalidades Principales

### Asistente de Prompts IA (Paso 2 y 3)
Chips interactivos que generan sugerencias contextuales para:
- Rasgos físicos: ojos, proporciones, accesorios, silueta, texturas, color
- Dimensiones narrativas: personalidad, motivación, historia, relación con el tema, público, frase icónica

### Botón "Generar Prompt Infografía" (Paso 6)
Genera un prompt estructurado en **10 bloques** listo para usar en ChatGPT, Gemini o Claude:
1. Encabezado e identidad del personaje
2. Introducción (usa el texto ingresado como base)
3. Bloques centrales con posicionamiento del personaje
4. Datos clave en formato visual
5. Línea de tiempo o proceso
6. Conclusión con frase icónica
7. Tipografía sugerida
8. Paleta cromática narrativa por bloques
9. Iconografía coherente con el estilo
10. Notas de composición y jerarquía visual

### Botón "Generar Informe PDF" (Paso 6)
Abre una ventana de impresión con un informe académico que incluye:

| Sección | Contenido |
|---------|-----------|
| Encabezado institucional | Logo IDC, nombre institución, badge "Informe Académico" |
| Barra de curso | Proyecto Ilustrador 2026, docente M. Quiroz, mquiroz@idc.edu.pe, fecha |
| Banner principal | **Título de la infografía** + nombre del personaje (degradado institucional) |
| Introducción | Texto de apertura destacado con borde violeta |
| Datos del estudiante | Apellidos, nombres, correo, código |
| Identidad visual | Nombre, edad, estilo, paleta con chips de color |
| Descripción narrativa | Texto multidimensional en recuadro |
| Acción y conflicto (3.6) | Los 12 campos del paso 3.6 en tabla estructurada |
| Función pedagógica | Título, tema, mensaje, público, tipo de narración |
| Crédito de autoría | Autor, institución, contacto, versión |
| Fuentes de información | Lista bibliográfica completa |
| Créditos de imágenes | Lista de créditos + notas de derechos de autor |
| Firma docente | Mg. Mario Quiroz / mquiroz@idc.edu.pe / fecha de generación |

---

## IDs de Campos Principales

```
nombres, apellidos, email, codigo
nombrePersonaje, edadPersonaje
selectedColors (armonías cromáticas)
caracteristicasFisicas, descripcionPersonaje
metaPrincipal, obstaculoCentral, miedoDebilidad, fraseIconica
hechoDesencadenante, secuenciaAcciones, desenlace, logrosFracasos
objetosIconicos, gustosManias, vozCaracteristica, gestualidadMovimiento
tituloInfografia, introduccionInfografia
publicoObjetivo, temaInfografia, mensajeCentral, tipoNarracion
autorNombre, autorInstitucion, autorContacto, versionObra
sourceList (fuentes), imageCreditList (créditos), copyrightNotes
```

---

## Datos de Configuración

```
DESTINO_EMAIL = 'mquiroz@idc.edu.pe'
totalSteps    = 6
Paso activo del preview = step6 (if step === 5 → updatePreview())
```

---

## Stack Técnico

- **HTML5** — estructura semántica, formulario con validación nativa
- **CSS3** — variables CSS, gradientes, animaciones, modo oscuro por defecto
- **JavaScript (vanilla)** — sin dependencias de frameworks
- **Font Awesome 6** — iconografía (CDN)
- **Google Fonts (Inter)** — tipografía del informe PDF
- Sin servidor — funciona completamente en el navegador del cliente

---

## Historial de Versiones

| Versión | Cambios principales |
|---------|-------------------|
| v1 | Formulario base con 5 pasos, selector de colores plano, envío por email |
| v2 | Correo institucional `mquiroz@idc.edu.pe`, botones de Prompt e Informe PDF, Paso 3.6 (Acción, Conflicto y Función Narrativa) |
| v3 | Sistema de Armonías Cromáticas Narrativas (27 paletas × 9 tonos emocionales), reemplaza selector plano |
| v4 | Campos "Título de la Infografía" e "Introducción de la Infografía" en Paso 3.6, integración completa en vista previa, Prompt y PDF |

---

## Licencia y Uso

Desarrollo académico interno — Instituto de Diseño y Comunicación (IDC), Lima, Perú.
Uso exclusivo para el curso **Proyecto Ilustrador 2026**.
© Mario Quiroz 2026 — Todos los derechos reservados.
