# Flaky Fix — bdev-flaky-fix

Skill para agentes de IA que diagnostica pruebas intermitentes y elimina dependencias no deterministas.

## Características

- Identifica estado compartido, sensibilidad al reloj y condiciones de carrera asíncronas.
- Reemplaza fixtures inestables por configuraciones deterministas.
- Evalúa la estabilidad de pruebas con escenarios de benchmark.
- Ayuda a estabilizar pipelines de pruebas en CI/CD.

## Estructura del Repositorio

- `SKILL.md`: Instrucciones principales del skill.
- `evals/evals.json`: Benchmarks de evaluación.
- `README.md`: Documentación en inglés.
- `README.es.md`: Documentación en español.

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

## Licencia

Licencia MIT