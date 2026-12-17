# Puzzle Matemático

Ficheros para construir e imprimir el Puzzle Matemático: libros de patrones en PDF, piezas y tablero en STL para impresión 3D, y un generador web de patrones.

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

Archivos STL en milímetros, un archivo por pieza. El juego completo necesita **8 trapecios, 8 triángulos y 1 tablero**.

| Archivo | Pieza | Dimensiones | Unidades | Enlace |
| --- | --- | --- | --- | --- |
| `trapecio.STL` | Trapecio | 50 × 25 × 25 mm | 8 | [trapecio.STL](3D/trapecio.STL) |
| `triangulo.STL` | Triángulo | 25 × 25 × 25 mm | 8 | [triangulo.STL](3D/triangulo.STL) |
| `tablero.STL` | Tablero 4×4 | 116 × 116 × 15 mm | 1 | [tablero.STL](3D/tablero.STL) |

Los STL están en milímetros. Ábrelos con tu laminador habitual (Bambu Studio, OrcaSlicer, PrusaSlicer, Cura…) y revisa la configuración de impresión antes de laminar.

### Web

`index.html`, `assets/`, `descargas.html` y `favicon.svg` forman el sitio publicado con GitHub Pages (rama `main`, carpeta raíz). El sitio se sirve compilado; el código fuente no forma parte de este repositorio.

## Enlaces

- Web: https://gregbarpa.github.io/puzzlematematico/
- Descargas: https://gregbarpa.github.io/puzzlematematico/descargas.html

## Licencia

Este repositorio no incluye una licencia de uso. Salvo autorización expresa del autor, todos los derechos están reservados.
