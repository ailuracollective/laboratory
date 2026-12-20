# test-bots

Proyecto de pruebas con Python + uv + release-please.
Estado: experimental (`0.1.0`)

> [!WARNING]
> Este repositorio es un banco de experimentos de herramientas, no un servicio ni un bot
> en producción. Aquí se prueban uv, release-please, ucache, GitHub Actions, labels y la
> sincronización de estándares: workflows, configuración y contenido pueden cambiar o
> romperse sin aviso. El sync de estándares sigue a propósito la rama `main` de
> [ailuracollective/standards](https://github.com/ailuracollective/standards), no una
> release estable.

## Inicio rápido

```bash
uv sync --extra dev   # instala dependencias (crea .venv)
uv run test-bots      # ejecuta el CLI
```

## Dónde mirar

- [AGENTS.md](AGENTS.md) — reglas para agentes y contribuidores.
- [docs/architecture.md](docs/architecture.md) — mapa del repo y de la automatización.
- [docs/background.md](docs/background.md) — por qué está armado así.
- [.github/workflows/](.github/workflows/) — CI, policy, release-please, labels,
  standard-sync y ucache.
- [src/test_bots/](src/test_bots/) — código del paquete.
- [pyproject.toml](pyproject.toml) — dependencias, entry point y herramientas.

## Qué no hace este repositorio

- No publica el paquete en ningún registry.
- No es un servicio ni un bot en producción: sirve para probar flujos.
- No sincroniza la configuración de releases fuera de este repositorio.

## Licencia

Sin licencia declarada.
