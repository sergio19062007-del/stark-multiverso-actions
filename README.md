# STARK MULTIVERSO

Proyecto educativo para aprender Git,
GitHub Actions e integración continua.

## Objetivo

Controlar las modificaciones realizadas en
los distintos universos de los Vengadores.

## Tecnologías

- Git
- GitHub
- Python
- GitHub Actions

## Ejecutar

python multiverso.py

## Pruebas

python -m unittest discover -s tests -v

## Estado

Proyecto en construcción.

## Automatización

Cada push o Pull Request hacia main ejecuta STARK-CI:
validación de sintaxis, pruebas unitarias e informe descargable.
La rama main está protegida y solo acepta cambios por Pull Request.
