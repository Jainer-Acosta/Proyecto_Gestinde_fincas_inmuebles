# 🏢 Sistema de Gestión de Conjuntos Residenciales y Arrendamientos

Aplicación web integral desarrollada para centralizar y automatizar la administración de propiedades horizontales, contratos de arrendamiento, facturación recurrente y control financiero.

---

## 🛠️ Tecnologías Utilizadas

* **Backend:** Java Web (JSP / Servlets)
* **Frontend:** HTML5, CSS3, Bootstrap 5
* **Base de Datos:** SQL *(Script de base de datos incluido en el repositorio)*
* **Arquitectura y Seguridad:** Control de acceso basado en roles (RBAC) y generación de documentos exportables en PDF.

---

## 🔐 Roles y Control de Acceso

El sistema cuenta con autenticación centralizada y permisos diferenciados según el perfil del usuario:

* **Administrador:** Acceso total a la configuración del sistema, gestión de propiedades, contratos, facturación, movimientos bancarios y reportes financieros.
* **Secretario:** Permisos operativos completos para la gestión administrativa diaria.
* **Inquilino:** Portal de autogestión con acceso restringido exclusivamente a sus contratos vigentes, perfil e historial de pagos.

<p align="center">
  <img width="450" alt="Pantalla de Inicio de Sesión" src="https://github.com/user-attachments/assets/1902d477-3d36-4549-985e-048a5cf5b822" />
</p>

---

## ✨ Funcionalidades Principales

### 👤 Portal del Inquilino
* **Consulta y Descarga de Recibos:** Visualización del estado de cuenta (pagados y pendientes) con vista previa y exportación directa a PDF.
* **Información de Arrendamiento y Perfil:** Consulta detallada de las condiciones del contrato activo y datos personales.

| Panel del Inquilino | Comprobante de Pago (PDF) |
| :---: | :---: |
| <img width="500" alt="Dashboard Inquilino" src="https://github.com/user-attachments/assets/945f7de6-b875-4fdd-ad4e-7f16698a43db" /> | <img width="260" alt="Detalle del Recibo" src="https://github.com/user-attachments/assets/d896b461-13af-4c1d-a247-3aee28eca40b" /> |

---

### 💼 Panel Administrativo y Operativo

<p align="center">
  <img width="800" alt="Dashboard Administrativo" src="https://github.com/user-attachments/assets/c1032ee0-2e75-427a-b797-7a6a362b3596" />
</p>

#### 1. Gestión de Propiedades, Unidades e Inquilinos
* **Edificios y Unidades:** CRUD completo para administrar edificios y sus respectivas divisiones (pisos, oficinas o locales), incluyendo control de estados (activo/deshabilitado).
* **Aprovisionamiento Automático de Usuarios:** Al registrar un nuevo inquilino en el sistema, se generan automáticamente sus credenciales de acceso en la base de datos.

<p align="center">
  <img width="750" alt="Gestión de Edificios" src="https://github.com/user-attachments/assets/8b171e66-4862-4a1d-8b8b-62126b15be3f" />
</p>

#### 2. Contratos y Facturación Inteligente
* **Gestión de Arrendamientos:** Vinculación de inquilinos con unidades disponibles.
* **Clonación de Recibos:** Funcionalidad diseñada para agilizar la facturación mensual, permitiendo duplicar recibos base conservando el consecutivo único por unidad y actualizando el periodo.
* **Cargos Adicionales y Filtros:** Edición dinámica de facturas para añadir conceptos extra (como parqueaderos) y filtrado rápido por fechas o estado de pago.

| Gestión y Clonación de Recibos | Factura con Cargos Adicionales |
| :---: | :---: |
| <img width="520" alt="Gestión de Recibos" src="https://github.com/user-attachments/assets/0b8142d0-c688-4062-8a7b-e6a60f13399c" /> | <img width="280" alt="Recibo Editado" src="https://github.com/user-attachments/assets/3923b444-32ad-4e84-af6b-2d352e627e56" /> |

#### 3. Módulo Financiero y Contable
* **Cuentas y Movimientos Bancarios:** Administración de cuentas bancarias y registro detallado de ingresos y egresos.
* **Reportes y Rentabilidad:** Generación de reportes financieros consolidados y análisis de ganancias por edificio.

| Reporte Financiero | Rentabilidad por Edificio |
| :---: | :---: |
| <img width="380" alt="Reporte Financiero" src="https://github.com/user-attachments/assets/b7e0cbcd-d783-4abf-9cbc-6172d5af39b5" /> | <img width="480" alt="Ganancias por Edificio" src="https://github.com/user-attachments/assets/d3f6d062-1939-4371-9498-f5b02abdca70" /> |

---

