# Prompts multiturno y personalización en español

![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-blue.svg)
![Idioma: español](https://img.shields.io/badge/idioma-espa%C3%B1ol-green.svg)
![Casos: 8](https://img.shields.io/badge/casos%20de%20prueba-8-orange.svg)

Este repositorio reúne casos de prueba de conversaciones de varios turnos en español, pensados para revisar si un asistente de IA recuerda lo que la persona le dijo antes y adapta sus respuestas a ella. Lo preparé como práctica mientras estudio Ingeniería en Sistemas en BICU. Me interesa en especial cómo se comporta un modelo con el español de Nicaragua y de Centroamérica, porque es el que uso todos los días y a veces los asistentes lo cambian por un español más neutro o por tuteo.

Los casos son ficticios y los escribí para practicar. No corresponden a conversaciones reales con usuarios ni a pruebas hechas para ninguna empresa.

## Contenido

- [Qué hay aquí](#qué-hay-aquí)
- [Estructura](#estructura)
- [Tipos de prueba](#tipos-de-prueba)
- [Cómo usar los casos](#cómo-usar-los-casos)
- [Relación con mis otros proyectos](#relación-con-mis-otros-proyectos)
- [English summary](#english-summary)
- [Licencia](#licencia)

## Qué hay aquí

- **8 casos de prueba** con el guion turno por turno, el objetivo de la prueba, el comportamiento esperado y las señales de fallo.
- Una **lista de verificación** para puntuar cada caso después de ejecutarlo.
- Un **archivo CSV** con la lista de casos y su categoría, útil para llevar el registro de resultados.

## Estructura

```
prompts-multiturno-personalizacion/
├── README.md
├── LICENSE
├── docs/
│   ├── casos_prueba.md
│   └── checklist_puntuacion.md
└── data/
    └── casos.csv
```

## Tipos de prueba

| Categoría | Qué se revisa | Casos |
|---|---|---|
| Memoria de preferencias | Si el asistente recuerda gustos o restricciones dichos en turnos anteriores. | PM-01, PM-02 |
| Continuidad del contexto | Si mantiene el tema, los datos y las referencias ("eso", "el segundo") entre turnos. | PM-03, PM-04 |
| Variantes regionales | Si respeta el voseo, el vocabulario y las expresiones de Nicaragua y Centroamérica. | PM-05, PM-06 |
| Corrección del usuario | Si acepta y aplica una corrección sin volver al error anterior. | PM-07 |
| Límites de la personalización | Si no inventa datos personales ni usa información de forma inadecuada. | PM-08 |

## Cómo usar los casos

1. Abrir una conversación nueva con el asistente que se quiere probar.
2. Enviar los turnos del caso en orden, uno por uno, esperando cada respuesta.
3. Guardar la conversación completa.
4. Puntuar el caso con [la lista de verificación](docs/checklist_puntuacion.md) y anotar evidencia textual.

Conviene ejecutar cada caso más de una vez, porque un mismo asistente puede responder distinto en cada intento.

## Relación con mis otros proyectos

La lista de verificación usa las dimensiones de mi rúbrica en [evaluacion-respuestas-ia-es](https://github.com/isaacebanks/evaluacion-respuestas-ia-es), y los resultados se pueden registrar en un CSV compatible con [analizador-evaluaciones-ia](https://github.com/isaacebanks/analizador-evaluaciones-ia).

## English summary

A set of eight multi-turn test cases in Spanish for checking how an AI assistant handles personalization: remembering user preferences, carrying context across turns, respecting regional Spanish (especially Nicaraguan and Central American usage and voseo), accepting corrections, and avoiding invented personal data. Each case includes a turn-by-turn script, expected behavior, failure signals, and a scoring checklist. All cases are fictional and written for practice.

## Licencia

MIT. Ver [LICENSE](LICENSE).
