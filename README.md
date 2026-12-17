# Puzzle Matemático

Ficheros para construir e imprimir el Puzzle Matemático: libros de patrones en PDF, piezas y tablero en 3MF para impresión 3D, y un generador web de patrones.

**Web:** https://gregbarpa.github.io/puzzlematematico/

## Contenido

### Patrones en PDF (`PDF/`)

Cada libro contiene 108 patrones con líneas de corte. La cuadrícula del nombre indica cuántos patrones caben por hoja.

| Libro | Patrones por hoja | Páginas | Enlace |
| --- | --- | --- | --- |
| Aprendiz 1×1 | 1 | 108 | [patrones-aprendiz-1x1.pdf](PDF/patrones-aprendiz-1x1.pdf) |
| Aprendiz 2×2 | 4 | 27 | [patrones-aprendiz-2x2.pdf](PDF/patrones-aprendiz-2x2.pdf) |
| Aprendiz 3×3 | 9 | 12 | [patrones-aprendiz-3x3.pdf](PDF/patrones-aprendiz-3x3.pdf) |
| Experto 1×1 | 1 | 108 | [patrones-experto-1x1.pdf](PDF/patrones-experto-1x1.pdf) |
| Experto 2×2 | 4 | 27 | [patrones-experto-2x2.pdf](PDF/patrones-experto-2x2.pdf) |
| Experto 3×3 | 9 | 12 | [patrones-experto-3x3.pdf](PDF/patrones-experto-3x3.pdf) |

- **Aprendiz:** muestra la cuadrícula y los bordes de las piezas.
- **Experto:** sin cuadrícula ni bordes (solo la forma del patrón).

### Piezas 3D (`3D/`)

Archivos 3MF listos para laminar. El juego completo necesita **8 trapecios, 8 triángulos y 1 tablero**.

| Archivo | Contenido | Enlace |
| --- | --- | --- |
| `Pieza2.3mf` | Plancha con 4 trapecios + 4 triángulos. Imprimir **2 veces** para completar las 8 + 8 piezas. | [Pieza2.3mf](3D/Pieza2.3mf) |
| `Pieza1.3mf` | 1 trapecio suelto (repuesto o prueba). | [Pieza1.3mf](3D/Pieza1.3mf) |
| `Tablero.3mf` | Tablero 4×4 de 116 × 116 mm. | [Tablero.3mf](3D/Tablero.3mf) |

Los 3MF se generaron con Bambu Studio (boquilla de 0,4 mm y capa de 0,2 mm). Ábrelos con Bambu Studio, OrcaSlicer u otro laminador compatible con 3MF y revisa la configuración de impresión antes de laminar.

### Web

`index.html`, `assets/`, `descargas.html` y `favicon.svg` forman el sitio publicado con GitHub Pages (rama `main`, carpeta raíz). El sitio se sirve compilado; el código fuente no forma parte de este repositorio.

## Enlaces

- Web: https://gregbarpa.github.io/puzzlematematico/
- Descargas: https://gregbarpa.github.io/puzzlematematico/descargas.html

## Licencia

Este repositorio no incluye una licencia de uso. Salvo autorización expresa del autor, todos los derechos están reservados.
