# Arquitectura temporal del currículo del PUCB

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25105937.svg)](https://doi.org/10.5281/zenodo.25105937)

Materiales complementarios de la Nota Técnica *Arquitectura temporal del
currículo del Profesorado Universitario en Ciencias Biológicas: línea de base
para la adecuación curricular en el marco del SACAU* (Universidad Nacional de
Misiones).

## Contenido

| Material | Descripción | Acceso |
|---|---|---|
| Complemento metodológico | Ejemplos de cálculo e interpretación de los indicadores temporales y de las ventanas del factor de trabajo total. | [Abrir](https://jr-1979.github.io/arquitectura-temporal-pucb/) |
| Simulador interactivo | Exploración de escenarios de carga horaria semanal y factores de trabajo total, con su expresión en créditos (CRE). | [Abrir](https://jr-1979.github.io/arquitectura-temporal-pucb/simulador.html) |
| Informe reproducible | Análisis descriptivo completo de la carga horaria prescripta, con el código en R. | [Abrir](https://jr-1979.github.io/arquitectura-temporal-pucb/informe.html) |

Los materiales interactivos requieren abrirse desde los enlaces anteriores;
no funcionan si el archivo HTML se abre directamente desde la computadora.

## Reproducibilidad

- `informe.qmd`: documento Quarto con el análisis completo.
- `estilos.css`: hoja de estilos del informe.
- `datos/plan_vigente.csv`: base curricular del plan vigente (40 espacios
  curriculares; 39 con carga horaria especificada).

Para reproducir el informe, abrir `informe.qmd` en RStudio con la carpeta
`datos/` en la misma ubicación y renderizarlo con Quarto.

## Alcance

Los escenarios y factores de trabajo total tienen carácter exploratorio. No
constituyen propuestas de modificación curricular ni estimaciones empíricas
del trabajo autónomo de los estudiantes.

## Cómo citar

Romero, J. A. (2026). *Análisis temporal del plan de estudios del Profesorado
Universitario en Ciencias Biológicas (UNaM): materiales reproducibles para la
adecuación al SACAU* [Software]. Zenodo. https://doi.org/10.5281/zenodo.25105937

Este DOI reúne todas las versiones y siempre lleva a la más reciente.

## Autor

Julio Alfredo Romero — Facultad de Ciencias Forestales, Universidad Nacional de
Misiones.
