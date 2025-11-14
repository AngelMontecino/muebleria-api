# Backend "Mueblería los muebles hermanos S.A"

Este proyecto es un backend funcional para la asignatura de Ingeniería de Software, desarrollado con Spring Boot y Java. El sistema gestiona un catálogo de muebles, maneja variantes de precios y procesa cotizaciones y ventas con descuento de stock en tiempo real.

Toda la funcionalidad se expone a través de una **interfaz de consola interactiva** (`CommandLineRunner`) que se inicia automáticamente al ejecutar la aplicación.

##  Funcionalidades Principales

El menú de la consola permite probar todas las funcionalidades requeridas:

* **Listar:**
    * `1. Listar Muebles`: Muestra todos los muebles (activos e inactivos) con su stock y tamaño.
    * `2. Listar Variantes`: Muestra todas las variantes de precios registradas.
    * `3. Listar Cotizaciones`: Muestra el historial de cotizaciones (pendientes, vendidas, canceladas).
* **Operaciones de Venta:**
    * `4. Crear Cotización`: Permite crear una nueva cotización para un mueble, variante y cantidad.
    * `5. Confirmar Venta`: Confirma una cotización, descuenta el stock y la marca como `VENDIDA`.
* **Administración:**
    * `6. Crear Nuevo Mueble`: Permite registrar un nuevo producto en el catálogo.
    * `7. Crear Nueva Variante`: Permite registrar un nuevo modificador de precio.
    * `8. Desactivar un Mueble`: Cambia el estado de un mueble a `INACTIVO`.
    * `9. Activar un Mueble`: Cambia el estado de un mueble a `ACTIVO`.
    * `10. Cancelar Cotización`: Cambia el estado de una cotización `PENDIENTE` a `CANCELADA`.
* **Sistema:**
    * `0. Salir y APAGAR servidor`: Cierra la aplicación.

##  Arquitectura y Patrones de Diseño

El proyecto está estructurado siguiendo una arquitectura por capas para una clara separación de responsabilidades:

### 1. Capa de Modelo (Entidades)
Define la estructura de los datos en la base de datos:
* **`Mueble`**: Representa un producto con su precio base, stock, estado (`ACTIVO`/`INACTIVO`) y tamaño (`GRANDE`/`MEDIANO`/`PEQUENO`).
* **`Variante`**: Tabla de consulta que almacena los modificadores de precio (ej. "Barniz Premium").
* **`Cotizacion` / `ItemCotizacion`**: Modelan la lógica de venta. Una `Cotizacion` agrupa múltiples `ItemCotizacion` (mueble, variante y cantidad).

### 2. Capa de Repositorio (Acceso a Datos)
Esta capa implementa el **Patrón Repository**. Utilizando Spring Data JPA, definimos interfaces (como `MuebleRepository` y `CotizacionRepository`) que abstraen por completo la lógica SQL, proporcionando métodos CRUD listos para usar.

### 3. Capa de Servicio (Lógica de Negocio)
Este es el "cerebro" de la aplicación (Patrón **Service Layer**), donde residen las reglas de negocio:
* **`CatalogoService`**: Maneja el CRUD de muebles, incluyendo su activación y desactivación.
* **`VentaService`**: Implementa la lógica de negocio más compleja:
    * `calcularPrecioItem`: Calcula precios con variantes (Req 4).
    * `crearCotizacion`: Genera una cotización en estado `PENDIENTE`.
    * `confirmarVenta`: Valida el stock (lanzando `StockInsuficienteException` si es necesario), descuenta el inventario y marca la cotización como `VENDIDA`.
    * `cancelarCotizacion`: Anula una cotización `PENDIENTE`.



##  Dependencias Implementadas

Las dependencias clave del proyecto (definidas en `pom.xml`) y su explicación son:

* **`spring-boot-starter-data-jpa`**: Dependencia principal para la persistencia (JPA e Hibernate), permitiendo mapear clases de Java (`@Entity`) a tablas de MySQL.
* **`spring-boot-starter-web`**: Provee el servidor web Tomcat (necesario para habilitar el `CommandLineRunner`).
* **`mysql-connector-j`**: Conector JDBC que permite a Spring Data JPA comunicarse con la base de datos MySQL.
* **`spring-boot-devtools`**: Herramienta de desarrollo que reinicia automáticamente la aplicación al detectar cambios en el código.
* **`spring-boot-starter-test`**: Provee JUnit 5 y Mockito, esenciales para cumplir el requisito de testing.

##  Pasos a Seguir para Ejecutar (con Visual Studio Code)

**Requisitos Previos:**
* Tener **Visual Studio Code** instalado.
* Tener instalado el **JDK de Java** (versión 21 o superior).
* Tener instalada la extensión **"Extension Pack for Java"** de Microsoft.
* Tener un servidor **MySQL** en ejecución (ej. XAMPP).

### Paso 1: Abrir el Proyecto
En VS Code, seleccionar `File > Open Folder...` y elegir la carpeta raíz del proyecto (`muebleria-api`).

### Paso 2: Base de Datos
Acceder a MySQL (ej. phpMyAdmin) y crear la base de datos vacía. Spring Boot creará las tablas automáticamente.

```sql
CREATE DATABASE muebleria;
```

### Paso 3: Configurar la Conexión
Revisar `src/main/resources/application.properties` y asegurarse de que el nombre de la base de datos, el usuario y la contraseña de MySQL sean correctos.

La configuración estándar es:
```properties
# URL de conexión. (Asegúrate de que 'muebleria' exista)
spring.datasource.url=jdbc:mysql://localhost:3306/muebleria

# Usuario y contraseña de MySQL (por defecto en XAMPP: root y sin contraseña)
spring.datasource.username=root
spring.datasource.password=

# Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false

# Silencia los logs de INFO del servidor
logging.level.org.springframework.web=WARN
logging.level.org.apache.catalina=WARN
```
### Paso 4: Cargar Dependencias (Maven)
Al abrir el proyecto, VS Code detectará el `pom.xml`. Si aparece una notificación, hacer clic en **"Yes"** o **"Reload Project"** para que descargue todas las dependencias.

### Paso 5: Ejecución del Proyecto
1.  En el explorador de archivos, navegar a `src/main/java/cl/muebleria/api/MuebleriaApiApplication.java`.
2.  Hacer clic en el botón **"Run"** (Ejecutar) que aparece sobre el método `main`.
3.  VS Code abrirá la pestaña **"TERMINAL"** y, tras el arranque, aparecerá el menú interactivo.

### Paso 6: Interactuar y Apagar
Interactuar directamente en la terminal de VS Code. Para finalizar, elegir la opción **"0. Salir y APAGAR servidor"**.




## Pruebas Unitarias (JUnit)
El proyecto incluye pruebas unitarias  que usan **Mockito** para simular la base de datos y probar la lógica de negocio en aislamiento.

Las pruebas unitarias se encuentran en los archivos:
* src/test/java/cl/muebleria/api/service/VentaServiceTest.java
* src/test/java/cl/muebleria/api/service/CatalogoServiceTest.java


**Tests Implementados:**
* `testConfirmarVenta_ConStockSuficiente()`: Verifica que el stock se descuente.
* `testConfirmarVenta_ConStockInsuficiente()`: Verifica que se lance la excepción `StockInsuficienteException` y el stock no se modifique.
* `testCalcularPrecioItem()`: Prueba el servicio de precios con y sin variantes.
* `testCrearMueble()`: Verifica que el estado por defecto sea `ACTIVO`.
* `testDesactivarMueble()`: Verifica que el estado cambie a `INACTIVO`.

**Ejecución en VS Code:**
Se pueden ejecutar desde la pestaña **"Testing"** (ícono de matraz) en la barra lateral de VS Code. Todas las pruebas deben pasar con un **check verde (✅)**.

