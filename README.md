# Sistema de Ventas – Unube

## Descripción del Proyecto
Este proyecto implementa un sistema de ventas para la empresa Unube, que permite:

- Registrar categorías, productos, clientes y ventas.
- Validar stock disponible al registrar una venta.
- Calcular el **total de venta** y el **IVA**.
- Consultar inventarios y ventas mediante vistas.
- Generar IDs automáticamente mediante **secuencias y triggers**.

Está desarrollado en **Oracle SQL**.

## Instrucciones de Ejecución

1. Abrir Oracle SQL Developer o cualquier cliente compatible con Oracle.
2. Ejecutar los scripts en el siguiente orden:
   1. `tablas.sql` → crea las tablas.
   2. `secuencias.sql` → crea las secuencias.
   3. `triggers.sql` → crea los triggers.
   4. `vistas.sql` → crea las vistas.
   5. `funciones_sp.sql` → crea el SP y funciones.
   6. `pruebas.sql` → realiza inserciones de prueba y consultas.
3. Consultar resultados usando SQL:
   - `SELECT * FROM CATEGORIA;`
   - `SELECT * FROM PRODUCTO;`
   - `SELECT * FROM CLIENTE;`
   - `SELECT * FROM VENTA;`
   - `SELECT * FROM VIW_PRODUCTO_CATEGORIA;`
   - `SELECT * FROM VIW_VENTA_CLIENTE_PRODUCTO;`

## Contenido del Proyecto

- Tablas: CATEGORIA, PRODUCTO, CLIENTE, VENTA
- Secuencias: SEC_ID_CATEGORIA, SEC_ID_PRODUCTO, SEC_ID_CLIENTE, SEC_ID_VENTA
- Triggers: TR_CATEGORIA_AUI, TR_PRODUCTO_AUI, TR_CLIENTE_AUI, TR_VENTA_AUI
- Vistas: VIW_PRODUCTO_CATEGORIA, VIW_VENTA_CLIENTE_PRODUCTO
- Stored Procedure: SP_REGISTRAR_VENTA
- Funciones: FN_TOTAL_VENTA, FN_CALCULAR_IVA

## Evidencias
- Capturas de pruebas unitarias y consultas (`/imagenes`)
- Diagrama Entidad-Relación (DER)

## Notas Adicionales
- Recomiendo truncar las tablas antes de hacer pruebas si ya contienen registros.
- Los IDs se generan automáticamente con secuencias y triggers.
- Todo está listo para ejecutarse directamente en Oracle SQL.
