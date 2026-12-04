![splash](splash.webp)

<p align="center">

🌐 [English](README.md) | **Español**

![Versión](https://img.shields.io/badge/Versión-0.0.4-informational)
![Skills](https://img.shields.io/badge/OpenCode-Skills-blue)

</p>

Diagnosticar fallos intermitentes en pruebas y eliminar fuentes de no determinismo en tu suite de pruebas.

## Características

- Detecta estado compartido, sensibilidad al reloj, condiciones de carrera asíncronas y semillas aleatorias.
- Reemplaza fixtures inestables por sustituciones deterministas.
- Maneja casos extremos: bucles anidados, APIs externas, estado de base de datos, ejecución paralelo.
- Incluye 5 escenarios de evaluación para pruebas completas.
- Proporciona salida estructurada con rutas de archivos y números de línea.

## Estructura del Repositorio

- `SKILL.md`: Instrucciones principales del skill.
- `evals/evals.json`: 5 benchmarks de evaluación.
- `README.md`: Documentación en inglés.
- `README.es.md`: Documentación en español.
- `CONTRIBUTING.md`: Guía de contribuciones.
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

## Casos Extremos

- Bucles anidados que causan fallos en cascada
- APIs externas (mockeadas vs sin mockear)
- Rollback de transacciones de base de datos
- Seguridad en ejecución paralela
- Problemas de timeout en entornos lentos

## Licencia

Licencia MIT