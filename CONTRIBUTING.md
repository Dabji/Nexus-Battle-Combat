# 🤝 Cómo contribuir / Contributing

---

# 🇪🇸 Español

Gracias por tu interés. **Nexus Battles VI** fue un proyecto académico de la UPB y su desarrollo principal terminó en octubre de 2026. Aun así, son bienvenidas las correcciones, las mejoras de documentación y las preguntas.

## Antes de empezar

- Los issues de los 15 repositorios se llevan en [Management](https://github.com/Dabji/Nexus-Battle-Management/issues). Para un error o una idea, abre uno allí e indica que es de `Nexus-Battle-Combat`.
- Una vulnerabilidad **no** va en un issue: sigue la [política de seguridad](SECURITY.md).
- Al participar aceptas el [código de conducta](CODE_OF_CONDUCT.md).

## Flujo de trabajo

1. Haz un _fork_ y crea una rama desde `develop`.
2. Nombra la rama según el cambio: `feat/…`, `fix/…`, `docs/…`, `test/…` o `refactor/…`.
3. Escribe los commits con [Conventional Commits](https://www.conventionalcommits.org/es/): `fix(combat): corregir …`.
4. Abre el Pull Request hacia `develop`, no hacia `main`.

## Comprueba tu cambio

```bash
npm ci
npm run lint
npm run format:check
npm run typecheck
npm run test:coverage
npm run build
```

La cobertura mínima es del **80 %**: por debajo, el comando falla.

## Reglas de arquitectura

- El dominio (`src/domain`) no importa NestJS, SDK de AWS, drivers ni adaptadores.
- La aplicación (`src/application`) depende de sus puertos, nunca de adaptadores concretos.
- Las implementaciones se eligen solo en `src/infrastructure/bootstrap`.
- Casos de uso como clases planas registradas con fábricas explícitas.
- **Las invariantes se declaran también en el motor de base de datos**, no solo en el código.
- Prohibido acceder a la base de datos de otro servicio, claves foráneas entre servicios y paquetes comunes de dominio (ADR-001).
- Toda operación que mueve créditos o productos de otro contexto lleva `operationId` y es idempotente (ADR-019).

## Pruebas

- Unitarias para dominio, aplicación y adaptadores.
- Integración con Supertest contra la aplicación NestJS real.
- Contra motor real con Testcontainers en `test/db`.
- **Cada afirmación importante lleva un control**: un caso que fallaría si fuera falsa. Una prueba que solo puede pasar no prueba nada.
- No se admiten pruebas vacías ni deshabilitadas sin justificación en el Pull Request.

## Qué esperamos de un Pull Request

- Un solo tema, con una descripción de **qué** cambia y **por qué**.
- Pruebas que fallarían sin tu cambio.
- Nada presentado como terminado si no lo está.
- Ni contraseñas, ni claves, ni tokens, ni datos personales.

---

---

# 🇺🇸 English

Thanks for your interest. **Nexus Battles VI** was an academic project at UPB and its main development ended in October 2026. Fixes, documentation improvements and questions are still welcome.

1. Issues for all 15 repositories live in [Management](https://github.com/Dabji/Nexus-Battle-Management/issues). Open one there first for bugs and ideas, and say it is about `Nexus-Battle-Combat`. Report vulnerabilities through the [security policy](SECURITY.md) instead.
2. Fork the repository and branch from `develop`: `feat/…`, `fix/…`, `docs/…`.
3. Use [Conventional Commits](https://www.conventionalcommits.org/).
4. Run the checks listed above.
5. Open the pull request against `develop`. One topic per pull request, with tests that would fail without your change.

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Never include passwords, keys, tokens or personal data.
