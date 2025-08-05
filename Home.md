
# 1. PROPÓSITO GENERAL  
Diseñar un portal web para la gestión de solicitudes de compra, integrado con Microsoft Dynamics 365 Business Central (D365BC). El portal permitirá registrar, aprobar, gestionar y convertir solicitudes de compra en pedidos de compra, con integraciones en tiempo real y trazabilidad completa del proceso.

# 2. ALCANCE  

**Módulos cubiertos**  
- Solicitudes de Compra
- Aprobaciones
- Asignación de Compradores
- Gestión por Compradores
- Integración con Business Central

**Exclusiones**
- Proceso de pago
- Recepción de bienes/servicios

# 3. USUARIOS DESTINATARIOS  

- **Solicitantes:** Usuarios que crean y envían solicitudes de compra.
- **Aprobadores:** Responsables de validar solicitudes.
- **Compradores:** Encargados de la gestión de las solicitudes de compra y envío a D365BC.
- **Jefe de Compras:** Asignan compradores y reasignan solicitudes.

# 4. REQUISITOS FUNCIONALES
## Funcionalidad: Configuraciones del Sistema
| Código | Descripción |
| --- | --- |
| RF-001 | Se debe tener un check para indicar si se permiten compras a proveedores fijo, en ese caso en las solicitudes de compra se habilitan los campos asociados a esta funcionalidad |
| RF-002 | Configuración para habilitar dimensiones a nivel del detalle, se pueden colocar 8 columnas diferente, las columnas en la solicitudes se deben habilitar según la selección en la configuración |
| RF-003 | Se debe tener un check para indicar si se permiten contratos, en ese caso en las solicitudes de compra se habilitan los campos asociados a esta funcionalidad |
| RF-004 | Se debe tener un campo para asociar la divisa funcional |
| RF-005 | Se debe tener un check para habilitar múltiples consecutivos para la creación de pedido de compra |


## Funcionalidad: Maestros del Sistema
| Código | Descripción |
| --- | --- |
| RF-006 | Catálogo para el control de las áreas organizacionales, debe tener código y descripción |
| RF-007 | Catálogo de monedas, debe estar integrado a D365 BC |
| RF-008 | Catálogo de proveedores, debe estar integrado a D365 BC |
| RF-009 | Catálogo de productos, debe estar integrado a D365 BC |
| RF-010 | Catálogo de activos fijos, debe estar integrado a D365 BC |
| RF-011 | Catálogo de cuentas contables, debe estar integrado a D365 BC |
| RF-012 | Catálogo de almacenes, debe estar integrado a D365 BC |
| RF-013 | Catálogo de dimensiones, debe estar integrado a D365 BC |
| RF-014 | Catálogo de códigos de dimensiones, debe estar integrado a D365 BC |
| RF-015 | Catálogo de contratos, debe estar integrado a D365 BC |
| RF-016 | Catálogo de términos de pago, debe estar integrado a D365 BC |
| RF-017 | Catálogo de forma de pago, debe estar integrado a D365 BC |

## Funcionalidad: Solicitudes de Compra

| Código | Descripción |
| --- | --- |
| RF-018 | El sistema deberá permitir crear solicitudes de compra para el rol marcado como solicitante |
| RF-019 | El encabezado de las solicitudes debe tener los siguientes campos: Número consecutivo de la solicitud (generado automáticamente), fecha del documento (fecha y hora del sistema), nombre del solicitante (usuario autenticado que realiza la solicitud), detalle general de la compra (campo texto), selección del área (proveniente de maestro del sistema), fecha de entrega requerida (campo de fecha), prioridad (alta, media, baja), moneda en la que se realiza la solicitud (integrado a D365 BC), indicador tipo check para indicar si es una compra a proveedor fijo (opcional), en caso afirmativo de compra a proveedor fijo, campo de selección del proveedor fijo y justificación del proveedor fijo (campo texto) |
| RF-020 | El detalle de la solicitud debe incluir líneas con las siguientes columnas: tipo (producto, activo fijo, cuenta), código asociado según el maestro del tipo seleccionado en la anterior columna, descripción, almacén, cantidad, unidad de medida, descripción detallada (campo texto para describir el detalle de la compra), centros de costo / orden interna / proyecto (desde maestro de dimensiones y códigos), y opción de consulta de inventario si aplica. |
| RF-021 | Se permitirá la anulación de solicitudes de compra |
| RF-022 | El sistema deberá contar con un botón para enviar la solicitud de compra a aprobación, activable solo si todos los campos obligatorios del encabezado y al menos una línea han sido diligenciados correctamente. |
| RF-023 | Cada solicitud podrá tener adjuntos de documentos relevantes desde el momento de su creación. |
| RF-024 | Cada línea podrá asociarse a una partida presupuestaria según cuenta contable y centro de costos, consultando el presupuesto en D365BC en tiempo real. |
| RF-025 | El sistema deberá registrar trazabilidad de los eventos: creación, aprobación, envío a D365BC, etc. y mostrarse una línea de tiempo con estas actividades |


## Funcionalidad: Aprobaciones

| Código | Descripción |
| --- | --- |
| RF-026 | El sistema deberá integrarse con Power Automate para ejecutar el flujo de aprobación de cada solicitud. Una vez que la solicitud sea enviada, quedará en estado "Esperando Aprobación", y Power Automate gestionará la aprobación. Cuando la aprobación se confirme, el estado deberá actualizarse automáticamente para permitir continuar con el flujo. |

## Funcionalidad: Asignación de Compradores

| Código | Descripción |
| --- | --- |
| RF-027 | Se debe tener un listado de las solicitudes de compra pendiente de asignación de compradores |
| RF-028 | El Jefe de Compras deberá poder asignar compradores a solicitudes aprobadas. |
| RF-029 | Se permitirá reasignar solicitudes a otro comprador. |
| RF-030 | El sistema deberá notificar al comprador asignado por correo o app a quien se asigno la solicitud la compra. |

## Funcionalidad: Gestión del Comprador

| Código | Descripción |
| --- | --- |
| RF-031 | El comprador podrá modificar las solicitudes de compra con datos finales: proveedor ganador, divisa, TRM negociada (campo opcional en caso que corresponda a una divisa diferente a la moneda funcional), términos de pago, forma de pago, valor por línea, adjuntar documentación |
| RF-032 | En caso que la solicitud de compra genere la elaboración de un contrato, se debe marcar un check de que pertenece a contrato y seleccionar el número de contrato en D365 BC |
| RF-033 | El comprador podrá enviar la solicitud como pedido de compra a D365BC mediante servicio web, en caso de que la configuración múltiples consecutivos se encuentre activa, se debe seleccionar el consecutivo que se debe usar para enviar el pedido |
| RF-034 | Al enviarse a D365BC, se deberá almacenar el número de pedido y cambiar el estado de la solicitud a "Procesada". |


# 5. REQUISITOS NO FUNCIONALES  
**Rendimiento**
- Respuesta de integraciones a D365 BC muy rápidas.
    
**Seguridad**
- Acceso por roles: solicitante, aprobador, comprador, administrador.
- Autenticación requerida para acceder a cualquier funcionalidad.
- Integración con usuarios de Office
    
**Disponibilidad**
- Portal disponible 24/7 salvo mantenimientos programados.

# 6. INTERFACES  

| Módulo | Tipo | Nombre / Descripción |
| --- | --- | --- |
| Configuraciones | Pantalla | Configuración general del sistema: proveedor fijo, contratos, monedas, divisa funcional, dimensiones habilitadas, múltiples consecutivos para pedidos |
| Maestros del Sistema | Pantalla | Mantenedor de áreas organizacionales |
| Maestros del Sistema | Integración | Sincronización de monedas desde D365 BC |
| Maestros del Sistema | Integración | Sincronización de proveedores desde D365 BC |
| Maestros del Sistema | Integración | Sincronización de productos desde D365 BC
| Maestros del Sistema | Integración | Sincronización de activos fijos desde D365 BC
| Maestros del Sistema | Integración | Sincronización de cuentas contables desde D365
| Maestros del Sistema | Integración | Sincronización de almacenes desde D365 BC |
| Maestros del Sistema | Integración | Sincronización de dimensiones desde D365 BC |
| Maestros del Sistema | Integración | Sincronización de códigos de dimensiones desde D365 BC |
| Maestros del Sistema | Integración | Sincronización de contratos desde D365 BC |
| Maestros del Sistema | Integración | Sincronización de términos de pago desde D365 |
| Maestros del Sistema | Integración | Sincronización de formas de pago desde D365 BC |
| Solicitudes | Pantalla | Listado del estado de las solicitudes |
| Solicitudes | Pantalla | Formulario de solicitud de compra (encabezado y líneas) |
| Solicitudes | Integración | Consulta de inventario por producto en tiempo real (D365 BC) |
| Solicitudes | Integración | Consulta de presupuesto en tiempo real (D365 BC) |
| Aprobaciones | Integración | Flujo de aprobación mediante Power Automate |
| Asignación de Comprador | Pantalla | Listado de solicitudes pendientes de asignación / reasignación |
| Asignación de Comprador | Notificación | Alerta por correo o app del comprador asignado |
| Comprador | Pantalla | Gestión de solicitud (modificación datos finales, carga de adjuntos, selección TRM) |
| Comprador | Integración | Envío del pedido de compra a D365BC |


# 7. CRITERIOS DE ACEPTACIÓN 

#### Solicitudes de Compra

- No se permitirá guardar solicitudes sin completar los campos obligatorios del encabezado y al menos una línea en el detalle.
- Los campos de tipo maestro (producto, cuenta, activo fijo, proveedor, etc.) deben validar que el código exista y esté activo.
- La descripción debe actualizarse automáticamente al seleccionar un código de producto, activo o cuenta.
- Si el tipo es “Producto” y el producto está marcado como inventariable, se habilitará la opción para consultar inventario.
- El botón de envío a aprobación solo estará activo si la solicitud cumple con todos los campos obligatorios y al menos una línea registrada.
- Se deben poder adjuntar archivos desde la creación de la solicitud.
- Las líneas de solicitud podrán asociarse correctamente a partidas presupuestarias activas según combinación de cuenta y centro de costos.
- Si se activa la opción de proveedor fijo, se habilitarán y validarán los campos correspondientes.
    

#### Aprobaciones

- Al enviar una solicitud, esta quedará en estado “Esperando Aprobación
- Power Automate deberá actualizar el estado de la solicitud a “Aprobada” o “Rechazada” según el flujo.
- El sistema solo permitirá continuar el flujo (asignación, modificación por comprador) si el estado es “Aprobada”.
    

#### Asignación y Gestión de Compradores

- Las solicitudes aprobadas deben aparecer en el listado para asignación de compradores.
- Al asignar o reasignar un comprador, se debe enviar notificación inmediata vía correo o app.
- El comprador podrá modificar los campos habilitados y adjuntar documentos solo si está asignado como comprador de la solicitud y no debe permitir modificar otros campos.
- Si se marca como perteneciente a contrato, se debe validar que el contrato exista en Business Central.
- En caso de divisa distinta a la funcional, debe habilitarse el campo para registrar TRM negociada.
    

#### Pedido de Compra

- El comprador solo podrá enviar la solicitud como pedido si tiene todos los datos obligatorios.
- Si está habilitado el uso de múltiples consecutivos, debe seleccionarse uno antes del envío.
- Al enviar a D365BC, debe recibirse confirmación del número de pedido y almacenarse.
- La solicitud debe cambiar automáticamente su estado a “Procesada”.

# 9. MODELO DE DATOS  

### Entidad: Monedas (Currency - #4)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| Code | Código de moneda | Texto | Sí | Único |
| Description | Descripción | Texto | Sí |  |

### Entidad: Proveedores (Vendor - #23)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| No. | Código del proveedor | Texto | Sí | Único |
| Name | Nombre del proveedor | Texto | Sí |  |
| Blocked | Estado de bloqueo | Booleano | No | Solo activos |
| Currency Code | Moneda asignada al proveedor | Texto | No | Relación con moneda |
| Payment Terms Code | Código de término de pago | Texto | No | Relación con términos de pago |


### Entidad: Productos (Item - #27)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| No. | Código de producto | Texto | Sí | Único |
| Description | Descripción del producto | Texto | Sí |  |
| Inventory | Tiene inventario | Booleano | No | Solo si aplica |
| Base Unit of Measure | Unidad de medida base | Texto | Sí |  |
| Item Category Code | Categoría del producto | Texto | No |  |
| Inventory Posting Group | Grupo contable de inventario | Texto | No |  |


### Entidad: Activos Fijos (Fixed Asset - #5600)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| No. | Código del activo | Texto | Sí | Único |
| Description | Descripción del activo | Texto | Sí |  |
| Acquired | Indicador de activo adquirido | Booleano | No |  |

### Entidad: Cuentas Contables (G/L Account - #15)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| No. | Código de cuenta | Texto | Sí | Único |
| Name | Nombre | Texto | Sí |  |
| Income/Balance | Ingreso/Saldo | Texto | Sí |  |
| Account Type | Tipo de Movs. | Opción | Sí || Filtradas por tipo Registro |

### Entidad: Almacenes (Location - #14)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| Code | Código del almacén | Texto | Sí | Único |
| Name | Nombre del almacén | Texto | Sí |  |

### Entidad: Dimensiones (Dimension - #348)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| Code | Código de dimensión | Texto | Sí | Único |
| Name | Nombre de dimensión | Texto | Sí |  |

### Entidad: Códigos de Dimensiones (Dimension Value - #349)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| Dimension Code | Código de la dimensión | Texto | Sí | Relación con dimensión |
| Code | Código del valor | Texto | Sí | Único por dimensión |
| Name | Nombre / descripción | Texto | Sí |  |

### Entidad: Términos de Pago (Payment Terms - #3)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| Code | Código de término de pago | Texto | Sí | Único |
| Description | Descripción | Texto | Sí |  |
| Due Date Calculation | Fórmula de fecha de vencimiento | Fórmula | No |  |

### Entidad: Formas de Pago (Payment Method - #281)

| Campo | Descripción | Tipo | Obligatorio | Validaciones |
| --- | --- | --- | --- | --- |
| Code | Código de forma de pago | Texto | Sí | Único |
| Description | Descripción | Texto | Sí |  |
