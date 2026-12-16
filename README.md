# Identificación y Caracterización de Vías Accesibles mediante Algoritmos de Visión por Computadora

**Trabajo Fin de Máster en Ciencia de Datos** — UOC  
Autor: Víctor Pariente González  
Tutor: Antonio Ruiz Falcó Rojas  
Fecha: Septiembre 2026 - Enero 2027

---

## Descripción breve



---

## Tabla de contenidos

- [Requisitos previos](#requisitos-previos)
- [Instrucciones de construcción](#instrucciones-de-construcción)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Contenido de la memoria](#contenido-de-la-memoria)
- [Resultados principales](#resultados-principales)
- [Código fuente](#código-fuente)
- [Productos generados](#productos-generados)
- [Cómo citar](#cómo-citar)
- [Autores y agradecimientos](#autores-y-agradecimientos)
- [Licencia](#licencia)

---

## Resultados principales

*Actualizar con los resultados finales del trabajo*

---

## Requisitos previos

Para compilar la memoria en LaTeX y trabajar con los ficheros fuente, necesitas:

- **LaTeX distribution** (TeX Live, MiKTeX o MacTeX)
  - En sistemas Ubuntu: `sudo apt-get install texlive-full`

- **latexmk** (gestor automático de compilación)
  - Incluido en la mayoría de distribuciones de LaTeX
  - Si utilizas Visual Studio Code, puedes instalar la extensión LaTeX Workshop.

---

## Instrucciones de construcción

### Generar los PDF de la memoria y los anexos

El trabajo se entrega en 5 PDF: la memoria y los anexos A, B, C y D, cada uno en su fichero (`TFM_Anexo_A.tex`, `TFM_Anexo_B.tex`, `TFM_Anexo_C.tex` y `TFM_Anexo_D.tex`).

```bash
# Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>
cd tfm-victor-pariente-ciencia-de-datos-uoc

# Compilar los 5 PDF (en este orden: cada uno lee las referencias del anterior)
latexmk -pdf TFM_Victor_Pariente_Gonzalez.tex TFM_Anexo_A.tex TFM_Anexo_B.tex TFM_Anexo_C.tex TFM_Anexo_D.tex
```

Los PDF generados estarán en `build/`:

| Documento | Fichero | Contenido |
|---|---|---|
| Memoria | `build/TFM_Victor_Pariente_Gonzalez.pdf` | Capítulos 1 a 7 |
| Anexo A | `build/TFM_Anexo_A.pdf` | Repositorios, gestión del proyecto, metodología de ingeniería de software, y planificación y riesgos |
| Anexo B | `build/TFM_Anexo_B.pdf` | Material complementario: requisitos, figuras y métricas del capítulo 6, e impacto en sostenibilidad |
| Anexo C | `build/TFM_Anexo_C.pdf` | Material complementario de los capítulos 2 y 3: marco normativo, tablas de datos y de viabilidad, y tablas de la revisión del estado del arte |
| Anexo D | `build/TFM_Anexo_D.pdf` | Uso de inteligencia artificial generativa y *skill* de auditoría |

Para compilar solo uno:

```bash
latexmk -pdf TFM_Victor_Pariente_Gonzalez.tex   # solo la memoria
latexmk -pdf TFM_Anexo_A.tex                     # anexo A
latexmk -pdf TFM_Anexo_B.tex                     # anexo B
latexmk -pdf TFM_Anexo_C.tex                    # anexo C
latexmk -pdf TFM_Anexo_D.tex                    # anexo D
```

Los anexos citan tablas y figuras de la memoria, y el anexo D también las de los anexos A, B y C. Si se compila uno solo, tienen que existir antes los ficheros auxiliares (`build/*.aux`) de los anteriores. En caso contrario, las referencias salen como «??» hasta compilarlos todos en el orden indicado.

El mismo comando lo ejecuta el *workflow* `.github/workflows/build-pdf.yml` en GitHub, y sube los 3 PDF a la *release*.

**Nota**: La primera compilación puede tardar varios minutos mientras LaTeX descarga y procesa todas las dependencias.

### Limpiar caché y archivos temporales

```bash
# Opción 1: limpiar con latexmk
latexmk -C

# Opción 2: limpiar completamente el directorio build
rm -rf build/
mkdir -p build
```

---

## Estructura del repositorio

```
.
├── TFM_Victor_Pariente_Gonzalez.tex         # Documento principal LaTeX
├── TFM_Anexo_A.tex, TFM_Anexo_B.tex, TFM_Anexo_C.tex, TFM_Anexo_D.tex  # Anexos A, B, C y D (PDF aparte cada uno)
├── capitulos/                               # Capítulos de la memoria
│   ├── 01-introduccion/
│   │   ├── 01-introduccion.tex             # Capítulo: Introducción y motivación
│   │   └── figuras/                        # Figuras específicas de este capítulo
│   ├── 02-01-marco-legal/
│   │   ├── 02-01-marco-legal.tex           # Normativa y requisitos legales
│   │   └── figuras/
│   ├── 02-02-caracteristicas-accesibilidad/
│   │   ├── 02-02-caracteristicas-accesibilidad.tex
│   │   └── figuras/                        # vados.tex, obras.tex, etc.
│   ├── 03-estado-del-arte/
│   ├── 04-arquitectura-del-sistema/
│   ├── 05-diseno-implementacion/
│   ├── 06-resultados-evaluacion/
│   ├── 07-conclusiones-trabajos-futuros/
│   ├── 08-glosario/
│   ├── 09-bibliografia/
│   └── appendix/                           # Secciones de los anexos (repositorios, metodología, planificación, requisitos, figuras, métricas, impacto, IA y skill)
├── figuras/                                 # Imágenes globales (no específicas de capítulos)
├── plantilla-uoc/                           # Plantilla LaTeX de UOC
├── build/                                   # Directorio de salida (archivos compilados)
├── referencias.bib                          # Base de datos bibliográfica
└── .latexmkrc                               # Configuración de compilación

```

---

## Contenido de la memoria

### 1. Introducción
Contextualización del problema, motivación y objetivos del trabajo.

### 2. Características de vías accesibles. Marco legal y normativo
Revisión de la normativa legal estatal sobre las vías urbanas accesibles.
Requisitos técnicos de las características de las vías accesibles.

### 3. Estado del arte
Análisis de textos científicos que aborden problemas similares y puedan servir de base para este trabajo.

### 4. Arquitectura del sistema
Descripción del sistema en su conjunto: desde el tratamiento de datos, segentación semántica, clasificación y evaluación.

### 5. Diseño e implementación de los algoritmos
Diagramas de diseño, secuencia y clase con los detalles técnicos de los modelos utilizados, y las estrategias de entrenamiento, predicción y evaluación utilizadas.

### 6. Resultados y evaluación
Resultados de las predicciones y evaluación del rendimiento y precisión.

### 7. Conclusiones y trabajos futuros
Conclusiones y aprendizajes tras la elaboración del proyecto y futuras líneas de investigación o desarrollo.

### 8. Glosario
Diccionario de consulta útil para definiciones de términos y siglas.

### 9. Bibliografía
Listado de todas las referencias utilizadas en la realización del trabajo.

---

## Resultados principales

### Figuras y visualizaciones
Las figuras generadas durante el trabajo se encuentran en el directorio `figuras/`.

---

## Código fuente

El código de los algoritmos estará en repositorios separados específicos:

- **tfm-urban-accessibility-ml**
  - Link: `https://github.com/vicpari89/tfm-urban-accessibility-ml`
  - Descripción: `Repositorio con las transformaciones de datos y los modelos`

*Nota: pendiente de actualizar*

---

## Productos generados

Los siguientes productos/artefactos se encuentran en:

*Nota: pendiente de actualizar*

---

## Cómo citar

Si utilizas este trabajo en tu investigación, por favor cítalo como:

```bibtex
@mastersthesis{pariente2026,
  author = {Pariente González, Víctor},
  title = {Pendiente},
  school = {Universitat Oberta de Catalunya},
  year = {2026},
  month = {September}
}
```

---

## Autores y agradecimientos

**Autor:** Víctor Pariente González

**Tutor:**
- Antonio Ruiz Falcó Rojas

**Agradecimientos:** 

---

## Licencia

Este trabajo está licenciado bajo Creative Commons Atribución (CC BY).

Consulta el archivo de licencia completo en la memoria PDF para más detalles sobre las condiciones de uso y distribución.

---

## Contacto y preguntas

Para preguntas sobre el contenido de este trabajo o colaboraciones futuras:
- Email: vicpari@uoc.edu

---

**Última actualización:** Septiembre 2026
