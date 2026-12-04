# TPI Organización Empresarial — Corts-Romeo

Repositorio del Trabajo Práctico Integrador de Organización Empresarial (TUPAD, UTN).

## Integrantes

- Franco Corts-Romeo

Estado del proyecto: Entrega 1 aprobada; Entrega 2 en preparación

## Historias de usuario

1. Como **encargada de mostrador**, quiero registrar un pedido telefónico en el sistema, para que no se pierda ni se transcriba mal al cuaderno.
2. Como **repartidor**, quiero ver los pedidos que tengo asignados con su dirección, para organizar el recorrido sin preguntar en el local.
3. Como **dueño de la panadería**, quiero ver el stock actualizado de cada producto, para saber qué reponer sin contar a mano.

### Criterios de aceptación

**Historia 1 — registrar un pedido**
- El pedido guarda cliente, productos, cantidades, dirección y hora de entrega.
- No se puede confirmar un pedido sin al menos un producto cargado.

**Historia 2 — ver pedidos asignados**
- El repartidor ve solo los pedidos asignados a él, ordenados por hora de entrega.
- Cada pedido muestra la dirección completa y un teléfono de contacto.

**Historia 3 — stock actualizado**
- Al confirmar un pedido, el stock de cada producto se descuenta en el momento.
- Los productos por debajo del mínimo aparecen destacados en la lista.
