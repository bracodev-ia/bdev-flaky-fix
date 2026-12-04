![splash](splash.webp)

<p align="center">

🌐 [English](README.md) | **Español**

![Versión](https://img.shields.io/badge/Versión-0.0.3-informational)
![Skills](https://img.shields.io/badge/OpenCode-Skills-blue)

</p>

Diagnosticar fallos intermitentes en pruebas y eliminar fuentes de no determinismo en tu suite de pruebas.

## Características

- Identifica estado compartido, sensibilidad al reloj y condiciones de carrera asíncronas.
- Reemplaza fixtures inestables por configuraciones deterministas.
- Evalúa la estabilidad de pruebas con escenarios de benchmark.
- Incluye guardrails para modificaciones seguras de pruebas.
- Ayuda a estabilizar pipelines de pruebas en CI/CD.

## Estructura del Repositorio

- `SKILL.md`: Instrucciones principales del skill.
- `evals/evals.json`: Benchmarks de evaluación.
- `README.md`: Documentación en inglés.
- `README.es.md`: Documentación en español.
- `LICENSE`: Licencia MIT.

## Instalación

```bash
mkdir -p .opencode/skills/bdev-flaky-fix
cp SKILL.md .opencode/skills/bdev-flaky-fix/SKILL.md
```

## Uso

Actívala cuando una prueba pase en local pero falle de forma intermitente en CI.

## Evaluación

Ejecuta los escenarios de evaluación para verificar el comportamiento del skill:

```bash
# Verifica cada escenario en evals/evals.json
```

## Límites y Verificación

- **Fuera de alcance**: No modifica código de producción, solo archivos de pruebas.
- **Sin eliminación**: Nunca elimina pruebas; solo corrige su no determinismo.
- **Valores seguros**: Siempre respalda o documenta el estado original de la prueba antes de cambios.
- **Verificación**: Ejecuta la suite de pruebas en orden aleatorio, 3+ veces para confirmar estabilidad.

## Licencia

Licencia MIT