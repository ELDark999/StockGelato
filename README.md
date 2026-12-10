# 🍨 StockGelato — Proyecto Final (Generación T Stage 2)

Aplicación web full-stack para gestión de inventario y alertas de reposición en una heladería, desarrollada siguiendo **Spec-Driven Development (SDD)** y arquitectura en capas.

## Estructura del Proyecto
- `docs/spec.md` y `docs/plan.md`: Especificación funcional y plan de tareas previo al código.
- `AGENTS.md` y `.cursor/agents/revisor.md`: Reglas de arquitectura y subagente revisor de seguridad (`readonly: true`).
- `migrations/001_init.sql`: Esquema relacional SQLite (`productos` y `movimientos_stock`).
- `src/`: Backend Node.js + Express separado en `controllers/`, `services/` y `repositories/`.
- `public/`: Interfaz web responsive conectada vía `fetch`.
- `tests/`: Pruebas unitarias de reglas de negocio con `node:test`.

## Cómo ejecutarlo localmente
1. Copiar `.env.example` a `.env`.
2. Instalar dependencias:
   ```bash
   npm install