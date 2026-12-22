```mermaid
flowchart TD
    Inicio([Inicio]) --> OV1[ Ventas]
    OV1 --> OV2@{ shape: doc, label: "Generar Orden de venta" }
    OV2 --> FACTIBLE{¿Es posible producir?}
    FACTIBLE -- Sí --> PR@{ shape: doc, label: "Generar Orden de Trabajo"}
    FACTIBLE -- No --> Sub[Subcontratar ]
    PR--> AREA{¿Es un Premoldeado?}
    AREA -- Sí --> PREMOLDEADO[Sector Premoldeado]
    AREA -- No --> HORMIGON[Planta Hormigón]
    PREMOLDEADO --> DIRECTO{¿Es pedido directo?}
    DIRECTO -- Sí -->  OV4@{ shape: doc, label: "Generar Orden de venta" }
    DIRECTO -- No --> INVENTARIO
    OV4 --> PR2@{ shape: doc, label: "Generar Orden de Trabajo"}
    PR2 --> INVENTARIO
    HORMIGON --> INVENTARIO
    INVENTARIO --> RECURSOS
    RECURSOS{¿Faltan recursos?}
    RECURSOS -- No --> PRODD[Producir]
    RECURSOS -- Sí --> SOLI@{ shape: doc, label: "Generar Solicitud de Materiales"}
    SOLI --> COMPRAS[Validar 'Orden de Compra']
    COMPRAS --> AUTORIZACOMPRA{¿Orden de Compra autorizada?}
    AUTORIZACOMPRA -- NO --> PRESUPUESTONO[Rechazar Orden de Compra]
    AUTORIZACOMPRA -- Sí --> PRESUPUESTO[Solicitar Presupuesto]
    PRESUPUESTO --> PROVEEDOR@{ shape: doc, label: "Generar Presupuesto de Proveedor"}
    PROVEEDOR --> OFERTA[Seleccionar mejor oferta]
    OFERTA --> OC@{ shape: doc, label: "Generar Orden de Compra" }
    OC --> RECEPCION[Recibir los materiales]
    RECEPCION --> ENTRADA@{ shape: doc, label: "Generar Entradas de inventario"}
    ENTRADA --> NOTIFICARPROD[Notificar encargados de Producción]
    NOTIFICARPROD --> FIN([Fin])
```
