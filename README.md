# test-bots

Proyecto de pruebas con Python + uv + release-please.
Estado: experimental (`0.1.0`)

## Inicio rápido

```bash
uv sync --extra dev   # instala dependencias (crea .venv)
uv run test-bots      # ejecuta el CLI
```

## Dónde mirar

- [AGENTS.md](AGENTS.md) — reglas para agentes y contribuidores: checks, PRs y convenciones.
- [.github/workflows/](.github/workflows/) — CI, policy, release-please y ucache.
- [src/test_bots/](src/test_bots/) — código del paquete (`config`, `runner`, `utils`, CLI).
- [pyproject.toml](pyproject.toml) — dependencias, entry point y configuración de herramientas.
- [release-please-config.json](release-please-config.json) y
  [.release-please-manifest.json](.release-please-manifest.json) — configuración y versión
  de release.

## Qué no hace este repositorio

- No publica el paquete en ningún registry.
- No es un servicio ni un bot en producción: sirve para probar flujos.
- No sincroniza la configuración de releases fuera de este repositorio.

## Licencia

Sin licencia declarada.
