# AGENTS.md — Reglas del Proyecto StockGelato

## Stack y Arquitectura
- **Backend:** Node.js + Express con arquitectura estricta en 3 capas (`Controller` -> `Service` -> `Repository`).
- **Base de datos:** SQLite (`node:sqlite`) inicializada mediante migraciones SQL en `/migrations`.
- **Frontend:** HTML5, CSS3 y JavaScript Vanilla servido desde `/public` consumiendo la API REST vía `fetch`.

## Reglas obligatorias
1. **Spec-Driven Development:** Ninguna funcionalidad se implementa sin estar definida primero en `docs/spec.md` y desglosada en `docs/plan.md`.
2. **Separación de capas:**
   - Los `Controllers` solo manejan HTTP (`req`, `res`, códigos de estado) y delegan al `Service`.
   - Los `Services` contienen toda la lógica de negocio y validaciones (incluyendo cálculo automático de estado de stock).
   - Los `Repositories` solo ejecutan consultas SQL parametrizadas.
3. **Regla de negocio crítica:** El cliente nunca define el campo `estado`. El backend lo calcula siempre según `cantidad` y `minimo_stock`.
4. **Seguridad:** Las operaciones de eliminación requieren el header `x-admin-token` válido (`401` si falta, `403` si es incorrecto). Nunca commitear `.env` ni `node_modules/`.