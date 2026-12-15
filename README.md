# Sistema de Gestión de Conjuntos Residenciales

Aplicación web integral diseñada para optimizar la administración operativa y financiera de conjuntos residenciales, edificios y propiedades en arriendo. Permite centralizar el control de inmuebles, contratos de arrendamiento, facturación periódica con generación de recibos en PDF, conciliación de movimientos bancarios y reportes de rentabilidad.

---

## Stack Tecnológico

* **Backend:** Java Web (JSP / Servlets)
* **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript
* **Base de Datos:** SQL Relacional *(Script de estructura y datos incluidos en el repositorio)*
* **Arquitectura:** Patrón MVC con control de acceso basado en roles (RBAC)

---

## Arquitectura de Roles y Seguridad

El sistema cuenta con autenticación centralizada y permisos granulares según el perfil del usuario:

* **Administrador:** Acceso total a todos los módulos operativos, financieros y de configuración.
* **Secretario:** Gestión operativa completa de inmuebles, inquilinos, contratos y facturación.
* **Inquilino:** Portal de autoservicio restringido exclusivamente a la consulta de su contrato, estado de cuenta y descarga de comprobantes.

### Pantalla de Inicio de Sesión (Acceso Unificado)
<img width="1354" height="1547" alt="Login del sistema" src="https://github.com/user-attachments/assets/1902d477-3d36-4549-985e-048a5cf5b822" />

---

## Portal del Inquilino (Autoservicio)

Vista principal al iniciar sesión con credenciales de arrendatario:
<img width="1890" height="1172" alt="Dashboard del inquilino" src="https://github.com/user-attachments/assets/945f7de6-875b-4fdd-ad4e-7f16698a43db" />

### 1. Consulta y Descarga de Recibos (PDF)
Visualización del historial de pagos (pendientes y pagados) con opción de previsualización detallada y exportación directa a formato PDF.

<img width="1897" height="1139" alt="Lista de recibos del inquilino" src="https://github.com/user-attachments/assets/b9e1452f-b951-4a5f-a7de-00161454e1af" />

<img width="648" height="1264" alt="Vista previa y descarga PDF del recibo" src="https://github.com/user-attachments/assets/d896b461-13af-4c1d-a247-3aee28eca40b" />

### 2. Detalle del Contrato de Arrendamiento ("Mi Alquiler")
Consulta de las condiciones vigentes, inmueble asignado, fechas y cánones acordados.
<img width="1867" height="1168" alt="Información del contrato de alquiler" src="https://github.com/user-attachments/assets/d564382a-0e23-4fea-8e0f-a5b167710a1b" />

### 3. Perfil de Usuario
Visualización de los datos personales y de contacto registrados en el sistema.
<img width="1843" height="1403" alt="Perfil del inquilino" src="https://github.com/user-attachments/assets/9f4216c6-8426-4041-a760-77732dcd2d8a" />

---

## Panel de Administración y Secretaría

Panel de control principal con acceso a todos los módulos de gestión:
<img width="3833" height="1782" alt="Dashboard administrativo" src="https://github.com/user-attachments/assets/c1032ee0-2e75-427a-b797-7a6a362b3596" />

### 1. Gestión de Edificios (CRUD y Control de Estado)
Administración del catálogo de edificios con soporte para creación, edición de datos y habilitación/deshabilitación lógica.

* **Listado general:**
<img width="2501" height="1032" alt="Listado de edificios" src="https://github.com/user-attachments/assets/8b171e66-4862-4a1d-8b8b-62126b15be3f" />

* **Formulario de registro y creación:**
<img width="1232" height="1423" alt="Modal crear edificio" src="https://github.com/user-attachments/assets/733e4e56-0090-42bd-a1d3-3819df5485b5" />
<img width="1215" height="1175" alt="Datos de nuevo edificio" src="https://github.com/user-attachments/assets/d7aac9fe-32a1-4bb5-91f9-5b98f3aa8f5a" />

* **Actualización de registro y edición:**
<img width="2500" height="970" alt="Edificio agregado en tabla" src="https://github.com/user-attachments/assets/1df667be-3374-43f2-b997-ac634532cb59" />
<img width="1232" height="1290" alt="Editar edificio" src="https://github.com/user-attachments/assets/98eb9c3c-764f-4570-bc43-bb239b2ba055" />

### 2. Gestión de Unidades Inmobiliarias
Creación y asignación de locales, oficinas o pisos vinculados directamente a cada edificio registrado.

* **Vista de unidades:**
<img width="2480" height="996" alt="Listado de unidades" src="https://github.com/user-attachments/assets/4bffcec1-5fc4-4eed-b341-4f5ae3023a0c" />

* **Registro de nueva unidad y confirmación en tabla:**
<img width="1233" height="1300" alt="Formulario nueva unidad" src="https://github.com/user-attachments/assets/812f3623-edd4-4f86-a807-f992835378fb" />
<img width="2449" height="930" alt="Unidad creada en lista" src="https://github.com/user-attachments/assets/32337142-4133-45d6-9489-3802d2a5bfda" />

### 3. Gestión de Inquilinos y Aprovisionamiento Automático de Cuentas
Al registrar un nuevo inquilino, el sistema genera automáticamente sus credenciales de acceso en la base de datos para habilitar su ingreso inmediato al portal de autoservicio.

* **Directorio de inquilinos:**
<img width="2456" height="1247" alt="Lista de inquilinos" src="https://github.com/user-attachments/assets/1dac95af-d00b-4bed-a477-6e297696594d" />

* **Registro y creación automática de credenciales:**
<img width="1474" height="1526" alt="Formulario nuevo inquilino" src="https://github.com/user-attachments/assets/5c2a361e-2a40-4162-95ad-1bdf5054107d" />
<img width="1474" height="1526" alt="Confirmación de creación de usuario" src="https://github.com/user-attachments/assets/58c8dc3b-2a8b-43ed-9313-1636e16c1ab1" />

* **Verificación en el directorio:**
<img width="2544" height="1426" alt="Inquilino registrado en tabla" src="https://github.com/user-attachments/assets/9299aea1-691f-4ffb-884c-bf47a938e073" />

### 4. Gestión de Contratos de Alquiler
Vinculación formal entre inquilinos y unidades disponibles dentro de los distintos edificios.

* **Listado de contratos:**
<img width="2478" height="831" alt="Lista de alquileres" src="https://github.com/user-attachments/assets/94f7aa2d-a13e-4fb4-85c0-0e54022d1c8d" />

* **Creación de nuevo contrato y actualización:**
<img width="1433" height="1422" alt="Formulario nuevo alquiler" src="https://github.com/user-attachments/assets/dffda1e0-9ada-4d2f-85c0-0e54022d1c8d" />
<img width="2471" height="929" alt="Alquiler registrado" src="https://github.com/user-attachments/assets/3f3e1fac-acb3-46f6-b4ba-65f78195a17d" />

### 5. Facturación, Clonación Masiva y Cargos Adicionales
Módulo avanzado de recaudación que permite:
* Asignar un número de recibo único por unidad que mantiene trazabilidad histórica mes a mes.
* Filtrar comprobantes por rango de fechas y estado de pago (pagado / pendiente).
* **Clonación de recibos:** Agiliza la facturación mensual replicando recibos base con actualización automática de fecha.
* **Edición de conceptos adicionales:** Permite anexar cobros variables (ej. parqueadero) recalculando el total de la factura dinámicamente.

* **Panel de facturación y filtros:**
<img width="2229" height="1716" alt="Módulo de gestión de recibos" src="https://github.com/user-attachments/assets/0b8142d0-c688-4062-8a7b-e6a60f13399c" />

* **Generación y visualización del recibo base:**
<img width="1333" height="1618" alt="Crear nuevo recibo" src="https://github.com/user-attachments/assets/0fd0a534-a73b-487e-9bd9-6c405dd61112" />
<img width="916" height="1626" alt="Detalle del recibo generado" src="https://github.com/user-attachments/assets/8dcfb8f5-87ea-4791-9cd7-a339bf1e3d86" />

* **Flujo de clonación de recibos:**
<img width="819" height="658" alt="Modal clonar recibo" src="https://github.com/user-attachments/assets/8d313dad-5337-45e7-97b1-b50683f91c00" />
<img width="2107" height="1437" alt="Recibo clonado exitosamente" src="https://github.com/user-attachments/assets/09172d8a-86ac-49fd-9233-58fffd8b3dfb" />

* **Edición de factura con cargo adicional (ej. Parqueadero) y actualización de total:**
<img width="1956" height="1650" alt="Agregar cargo adicional en factura" src="https://github.com/user-attachments/assets/45617b11-1343-46ab-a76f-0123783d285e" />
<img width="922" height="1695" alt="Factura actualizada con adicional" src="https://github.com/user-attachments/assets/3923b444-32ad-4e84-af6b-0123783d285e" />

---

## Módulo Financiero y Contable

### 1. Control de Movimientos Bancarios
Registro y seguimiento de ingresos y egresos asociados a la operación del conjunto.

<img width="2650" height="832" alt="Lista de movimientos bancarios" src="https://github.com/user-attachments/assets/c7c3c78a-8510-4448-bd57-e75fa700548e" />
<img width="1573" height="1544" alt="Registrar nuevo movimiento" src="https://github.com/user-attachments/assets/4a8c0c50-cd64-4600-822a-7a8d034c4cd3" />
<img width="2660" height="805" alt="Movimiento bancario registrado" src="https://github.com/user-attachments/assets/245eeaa7-c2b8-44af-9273-a1b89c50e07b" />

### 2. Administración de Cuentas Bancarias
Gestión de las cuentas receptoras vinculadas al recaudo y control financiero.

<img width="2470" height="801" alt="Listado de cuentas bancarias" src="https://github.com/user-attachments/assets/06e086d1-39cf-4b7c-bfc5-6172d5af39b5" />
<img width="1260" height="1258" alt="Formulario crear cuenta bancaria" src="https://github.com/user-attachments/assets/541b6d25-47d2-4297-9498-a339bf1e3d86" />
<img width="2496" height="737" alt="Cuenta bancaria añadida" src="https://github.com/user-attachments/assets/abe03bae-dee5-4b2b-8c0c-8e30a02be54d" />

### 3. Reportes Financieros y Rentabilidad por Edificio
Consolidación automática de estados financieros y cálculo de ganancias netas desglosadas por inmueble.

* **Reporte financiero general:**
<img width="1237" height="1617" alt="Reporte financiero" src="https://github.com/user-attachments/assets/b7e0cbcd-d783-4abf-9cbc-6172d5af39b5" />

* **Consolidado de ganancias por edificio:**
<img width="2247" height="1687" alt="Ganancias por edificio" src="https://github.com/user-attachments/assets/d3f6d062-1939-4371-9498-f5b02abdca70" />

---
