# Trabajo final · Cómputo Móvil 2027-1

**Equipo 4 · Grupo 03 · Prof. Ing. Marduk Pérez de Lara Domínguez**

Duque Malpica Victor Javier · López Estrada Carlos · Rodríguez García Brandon Donovan · Varela Jiménez Diego

## Heally: prevención y detección oportuna de diabetes tipo 2 e hipertensión arterial

Aplicación móvil de salud preventiva para adultos en México. Ayuda a conocer y vigilar el riesgo de diabetes tipo 2 e hipertensión arterial antes de que aparezcan los síntomas. **Orienta, no diagnostica.**

## Contenido de esta carpeta

| Archivo | Descripción |
|---|---|
| `trabajo_final.pdf` | Trabajo escrito (20 cuartillas, análisis técnico de la aplicación). |
| `trabajo_final.tex` | Fuente LaTeX del trabajo escrito. |
| `presentacion.pdf` | Láminas de presentación del proyecto. |
| `reporte_investigacion.pdf` | Reporte del segundo parcial (definición del problema y alcance) como anexo B. |
| `maqueta/` | Maqueta interactiva navegable (anexo A). |
| `assets/` | Escudos UNAM y FI usados por la fuente LaTeX. |

## Maqueta navegable

Un solo archivo HTML sin dependencias que recorre las 14 pantallas de Heally a tamaño real, con cálculos FINDRISC, NOM-030, NOM-015 e IMC funcionando con datos de ejemplo.

- **En línea:** https://carloosvii.github.io/Mobile-Computing/trabajo_final/maqueta/
- **Local:** abre `maqueta/index.html` en cualquier navegador moderno.

Incluye tres flujos de demostración (*Primer uso*, *Medir presión*, *Ir al médico*) y un panel lateral que documenta cada pantalla.

## Compilar el trabajo escrito

```bash
pdflatex trabajo_final.tex
pdflatex trabajo_final.tex
```

Requiere MiKTeX o TeX Live y los escudos en `assets/`.
