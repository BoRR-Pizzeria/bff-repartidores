# bff-repartidores

BFF de la app de repartidores ([front-repartidores-web](https://github.com/BoRR-Pizzeria/front-repartidores-web)), como Worker de Cloudflare: viajes, tracking GPS y entregas del [flujo de reparto](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/flujos/reparto.md).

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-0005](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0005-nomenclatura-de-repositorios.md); todavía sin código.

## Contexto

Parte del sistema [BoRR Pizzería](https://github.com/BoRR-Pizzeria). La arquitectura, los flujos de negocio y las decisiones viven en la [documentación de la organización](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/README.md).

- Es un adaptador ([ADR-0003](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0003-un-bff-por-aplicacion.md)): sesión de usuario del repartidor, RPCs como `start_trip` / `complete_delivery` ([ADR-0004](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0004-logica-de-dominio-en-rpcs.md)) e ingesta de ubicación de alta frecuencia (`delivery_locations`).
- Stack previsto: Cloudflare Workers.

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
