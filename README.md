# SIG Atai Sushi - Sistema de Información para la Gestión

**Curso:** ICN292 - Sistemas de Información para la Gestión  
**Semestre:** 2025/02  
**Universidad Técnica Federico Santa María** **Profesor:** Eloy Alvarado Narváez

## 1. Descripción del Proyecto

Este proyecto consiste en el desarrollo e implementación de un Sistema de Información para la Gestión (SIG) diseñado a medida para la PyME Atai Sushi. La solución es una plataforma de gestión que centraliza las operaciones críticas del negocio, permitiendo el control integral de inventarios, el costeo dinámico de recetas y el registro de ventas en un entorno unificado.

El sistema aborda y soluciona la problemática de la gestión manual y fragmentada, reemplazando el uso de planillas de cálculo y registros en papel por una base de datos relacional robusta.

Sus principales capacidades son:

Automatización Financiera: Cálculo automático del Costo de Mercadería Vendida (CMV) y generación de Estado de Resultados (P&L) en tiempo real.

Control de Stock: Descuento automático de ingredientes basado en recetas estándar al momento de la venta.

Gestión de Mermas: Registro y valorización de pérdidas para control de costos.

Interfaz Unificada: Panel de control para perfiles de Administrador, Caja y Cocina.

## 2. Tecnologías Utilizadas

* **Lenguaje de Programación:** Python 3.x
* **Interfaz Gráfica (GUI):** PyQt5 (Qt Designer)
* **Base de Datos:** MySQL
* **Conector de Base de Datos:** PyMySQL
* **Modelado de Procesos:** Bizagi Modeler (.bpm)

## 3. Estructura del Repositorio

El código fuente entregado está organizado de la siguiente manera:

* **`main.py`**: Archivo principal de ejecución. Contiene la lógica del negocio, conexión a la base de datos y orquestación de la interfaz gráfica.
* **`BDD_AtaiSushi.sql`**: Script SQL completo. Incluye la creación de la base de datos (`atai_sushi_sig`), tablas, inserción de datos iniciales (semilla), triggers de automatización y vistas.
* **`Proceso_Venta_Atai.bpm`**: Archivo fuente del diagrama de procesos de negocio (Bizagi).
* **Archivos de Interfaz (.ui)**:
  * `Ingreso_DB.ui`: Pantalla de inicio de sesión y conexión.
  * `Menu_Principal.ui`: Dashboard principal de navegación.
  * `Control_Stock.ui`: Módulo 1.1 para gestión de stock y alertas.
  * `Recetas.ui`: Módulo 1.2 para definición de recetas y costos.
  * `Proveedores.ui`: Módulo 1.3 para gestión de proveedores.
  * `Pedidos.ui`: Módulo 2 (Punto de Venta).
  * `Reporte_EERR.ui`: Visualización del Estado de Resultados.
  * `Submenu_Inventario.ui`, `Submenu_Reportes.ui`, `Submenu_Ventas_Gastos.ui`: Menús intermedios.

## 4. Guía de Instalación y Configuración

Sigue estos pasos secuenciales para desplegar el sistema en un entorno local:

### Paso 1: Configuración de la Base de Datos

1. Asegúrese de tener instalado **MySQL Server** (puede usar XAMPP, WAMP o MySQL Community Server).
2. Abra su herramienta de administración SQL (MySQL Workbench, DBeaver, etc.).
3. Ejecute el script **`BDD_AtaiSushi.sql`**.
   * _Acción:_ Este script creará la base de datos, las tablas y cargará los insumos y productos base.

### Paso 2: Configuración del Entorno Python

Asegúrese de tener Python instalado. Instale las dependencias necesarias ejecutando el siguiente comando en su terminal:

```bash
pip install PyQt5 pymysql
```

### Paso 3: Ejecución de la Aplicación

Navegue desde su terminal a la carpeta donde descargó este repositorio.

Ejecute el archivo principal:

Bash

python main.py

## &#x20;5. Manual de Uso Básico

### A. Inicio de Sesión

Al iniciar la aplicación, ingrese las credenciales de su servidor MySQL local (Host, Usuario y Clave). Si usa XAMPP por defecto, el usuario suele ser root y la clave vacía.

### B. Funcionalidades Principales

Módulo de Inventario:

Permite visualizar el stock actual. Los insumos bajo el stock mínimo se resaltan en rojo.

Permite registrar compras ("Entradas") y pérdidas ("Salidas"), actualizando el costo promedio automáticamente.

Módulo de Pedidos (TPV):

Seleccione productos del menú para armar un pedido.

Al confirmar la venta, el sistema descuenta automáticamente los ingredientes del inventario (según la tabla recetas) mediante Triggers SQL.

Reportes:

Estado de Resultados: Genera el reporte financiero filtrando por fechas, calculando Ingresos vs. CMV y Gastos.

KPIs: Muestra métricas de Tasa de Quiebre y Porcentaje de Mermas.

## 6. Autores (Equipo de Trabajo)

Cristian Álvarez Miranda

Maximiliano Hurtado Cerda

Joaquín López Lock

Ignacio Mera Solís
