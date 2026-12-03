# Flaky Fix

Skill para agentes de IA que diagnostica pruebas intermitentes y elimina dependencias no deterministas.

## Características
- Identifica estado compartido, sensibilidad al reloj y condiciones de carrera asíncronas.
- Reemplaza fixtures inestables por configuraciones deterministas.
- Ayuda a estabilizar pipelines de pruebas en CI/CD.

## Estructura del Repositorio
- `SKILL.md`: Instrucciones principales de la skill.
- `README.md`: Documentación en inglés.
- `README.es.md`: Documentación en español e inglés.

## Instalación
```bash
mkdir -p .opencode/skills/bdev-flaky-fix
cp SKILL.md .opencode/skills/bdev-flaky-fix/SKILL.md
```

## Uso

Actívala cuando una prueba pase en local pero falle de forma intermitente en CI.

## Licencia

Licencia MIT

## English Overview

An AI agent skill that diagnoses intermittent test failures and removes non-deterministic dependencies. Licensed under MIT.