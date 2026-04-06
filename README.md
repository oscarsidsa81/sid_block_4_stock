# sid_block_4_stock

`sid_block_4_stock` es un **metamódulo de Odoo 15** que agrupa e instala automáticamente un conjunto de módulos del dominio de stock.

## Objetivo

Este módulo no incluye datos propios ni lógica adicional; su función es servir como punto único de instalación para el bloque funcional de inventario definido por SIDSA.

## Módulos incluidos (dependencias)

Según el `__manifest__.py`, este metamódulo depende de:

- `sid_block_3_views`
- `sid_stock_base`
- `sid_stock_move_line_base`
- `sid_stock_actions_ov`
- `sid_stock_views_ov`

Al instalar `sid_block_4_stock`, Odoo resolverá e instalará estos módulos automáticamente.

## Datos cargados

- No carga archivos de datos (`data: []`).

## Información técnica

- **Nombre técnico:** `sid_block_4_stock`
- **Versión:** `15.0.1.0.0`
- **Licencia:** `LGPL-3`
- **Instalable:** `True`
- **Aplicación:** `False`
- **Auto-instalable:** `False`

## Instalación

1. Copia el módulo en tu ruta de addons de Odoo.
2. Actualiza la lista de aplicaciones.
3. Instala `sid_block_4_stock` desde Apps (activando el modo desarrollador si está oculto por categoría).

## Notas

- La categoría es `Hidden`, por lo que puede no aparecer en listados estándar de Apps sin filtros adecuados.
- Este módulo está orientado a facilitar despliegues por bloques funcionales.
