# Simulador de Sistema Bancario y Créditos (POO - Java)

Proyecto final de la asignatura de Programación Orientada a Objetos. Aplicación de escritorio desarrollada en Java que simula operaciones bancarias básicas y gestión de créditos mediante el sistema de amortización francés.

## Integrantes del Equipo
- **Juan Pablo Díaz Peñaloza**
- **Héctor Leonardo Torres Campos**
- **Samara Mardueño Bernardino**

---

## Arquitectura y Patrones Implementados
- **Arquitectura MVC (Modelo-Vista-Controlador):** Separación entre la lógica de flujo (`controller`), las entidades de negocio (`model`), la capa de persistencia (`data`) y las pantallas de interfaz gráfica en `SistemaBancario1`.
- **Patrón Singleton:** Implementado en la clase `BancoContext` para mantener una única instancia centralizada de los datos en memoria durante toda la ejecución.
- **Modularidad (Librería Independiente):** El módulo `amortizacion-lib` compila como un archivo `.jar` totalmente desacoplado de la interfaz gráfica y del dominio bancario, encargándose exclusivamente del cálculo matemático de las tablas de amortización.
- **Persistencia en Archivos Planos (`.csv`):** Carga automática al iniciar la aplicación (con manejo de excepciones si los archivos no existen) y guardado en los archivos `.csv` al realizar operaciones de caja, préstamos o guardar desde la vista de gerente.

---

## Estructura del Proyecto
```text
Simulador-Bancario-POO/
├── pom.xml                  # Configuración Maven multiproyecto
├── SistemaBancario1/        # Interfaz gráfica de escritorio (Swing / NetBeans)
│   └── datos/               # Archivos .csv activos de la aplicación
├── amortizacion-lib/        # Librería independiente de cálculo financiero (.jar)
├── banco-app/               # Lógica de negocio, controladores y persistencia CSV
├── datos-prueba/            # Archivos .csv con datos iniciales de respaldo (3 clientes y 1 gerente)
└── docs/                    # Diagramas UML (Clases, Paquetes y Secuencia) y visor HTML
```

---

## Requisitos Previos
1. **Java Development Kit (JDK):** Versión 17 o superior.
2. **Apache Maven:** Versión 3.9 o superior (incluido por defecto en NetBeans).

---

## Compilar y Ejecutar

### Interfaz Gráfica (`SistemaBancario1`)
La aplicación visual con ventanas inicia desde la clase **`Inicio`** dentro de **`SistemaBancario1`**.

1. Abre **`SistemaBancario1`** en NetBeans y asegúrate de que los `.jar` de `amortizacion-lib` y `banco-app` estén referenciados en las librerías del proyecto.
2. Ejecuta el proyecto (o corre la clase `Inicio`).
3. Los datos se leen y guardan en `SistemaBancario1/datos/` (si necesitas restaurar los datos originales, copia los archivos de `datos-prueba/` hacia `SistemaBancario1/datos/`).

### Módulos Maven (`amortizacion-lib` y `banco-app`)
En la carpeta raíz del proyecto, ejecutar:
```bash
mvn clean install
```
Para ejecutar la clase principal de `banco-app` desde terminal:
```bash
mvn -pl banco-app exec:java -Dexec.mainClass="com.banco.app.Main"
```

### Solución de errores comunes
- **`Could not find artifact com.banco:amortizacion-lib`:** Compilar primero `amortizacion-lib` con **Clean and Build** (o **Build**).
- **Faltan datos iniciales:** Copiar los archivos `.csv` de `datos-prueba/` a `SistemaBancario1/datos/`.

---

## Credenciales de Prueba
Al iniciar con los datos de ejemplo cargados, se encuentran disponibles los siguientes usuarios:

| Rol | Usuario | Contraseña |
| :--- | :--- | :--- |
| **Cliente** | `ana` | `1234` |
| **Cliente** | `luis` | `1234` |
| **Cliente** | `maria` | `1234` |
| **Gerente** | `gerente` | `admin` |

---

## Reglas de Negocio y Persistencia
- **Control de sobregiros:** Retirar efectivo o pagar una cuota sin saldo suficiente lanza `SaldoInsuficienteException` sin alterar el saldo.
- **Préstamos:** Tasa fija del 12% anual bajo el sistema francés usando `BigDecimal` (2 decimales, redondeo `HALF_UP`). Al aceptar un préstamo, el monto se suma al saldo y se registra la deuda.
- **Gestión de Gerente:** Permite consultar clientes, revisar sus transacciones/préstamos y registrar pagos de cuotas. La última cuota se ajusta para dejar el saldo en `0.00` y el estado pasa a `PAGADO`.
- **Formato de archivos `.csv`** (separador `;`, UTF-8, con encabezado):
```text
usuarios.csv       id;rol;username;password;nombre
cuentas.csv        idCuenta;idCliente;saldo
transacciones.csv  idTransaccion;idCuenta;tipo;monto;fecha;descripcion
prestamos.csv      idPrestamo;idCliente;idCuenta;montoOriginal;tasaAnual;plazoMeses;cuotasPagadas;estado;fechaInicio
```

---

## Pruebas Unitarias y de Integración
El repositorio incluye clases de prueba independientes que imprimen `OK` / `FALLO` por cada verificación:
- `amortizacion-lib/src/test/java/com/banco/amortizacion/PruebaAmortizacion.java` (15 verificaciones de cálculo financiero).
- `banco-app/src/test/java/com/banco/app/PruebaNegocio.java` (44 verificaciones de login, caja, préstamos, gerente y CSV).

---

## Documentación UML
Los diagramas de **Clases**, **Paquetes** y **Secuencia** se encuentran disponibles en la carpeta `docs/` en formato `.png`, código fuente PlantUML (`.puml`) y en el visor interactivo `docs/visor-uml-actualizado.html` (con los diagramas SVG integrados).