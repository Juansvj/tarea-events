# Sistema Inmobiliario - Base de Datos

## 📌 Descripción del proyecto

Este proyecto consiste en el diseño e implementación de una base de datos para la gestión de un sistema inmobiliario.
Permite administrar contratos, clientes y automatizar procesos mediante eventos en MySQL.

---

## 🗄️ Script de la base de datos

El archivo `database.sql` contiene:

* Creación de tablas
* Relaciones entre entidades
* Eventos automáticos

---

## ⚙️ Instrucciones de uso

1. Importar el archivo `database.sql` en MySQL o MariaDB.
2. Activar el programador de eventos:

   ```sql
   SET GLOBAL event_scheduler = ON;
   ```
3. Ejecutar consultas para verificar funcionamiento:

   ```sql
   SELECT * FROM reporte_actividad;
   SELECT * FROM alertas;
   SELECT * FROM notificaciones;
   ```

---

## 🧩 Estructura de módulos implementados

### 🔹 Gestión de contratos

Permite almacenar información de contratos de alquiler.

### 🔹 Gestión de clientes

Administra los datos de los clientes.

### 🔹 Eventos automáticos

* **EVT_VerificarVencimientosContratos:** Detecta contratos próximos a vencer.
* **EVT_ActualizarIndicadoresMercado:** Genera estadísticas del sistema.
* **EVT_GenerarReporteActividad:** Genera reportes de actividad.
* **EVT_EnviarNotificacionesClientes:** Registra notificaciones a clientes.
* **EVT_ControlarSeguimientoVisitas:** Gestiona seguimiento de procesos.

---

## 🚀 Tecnologías utilizadas

* MySQL / MariaDB
* SQL

---
