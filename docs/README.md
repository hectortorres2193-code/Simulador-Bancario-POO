# Diseño UML - Simulador de Sistema Bancario y Créditos

Diagramas de arquitectura y flujo del sistema. Los diagramas están disponibles en formato **PNG** (entrega y previsualización), en código fuente **PlantUML (`.puml`)** y en el visor interactivo **`visor-uml-actualizado.html`** (con los diagramas vectoriales SVG incrustados).

## Diagramas
1. **Diagrama de clases** - `diagrama-clases.png` / `diagrama-clases.puml`
2. **Diagrama de paquetes** - `diagrama-paquetes.png` / `diagrama-paquetes.puml`
3. **Diagrama de secuencia ("Aceptar Préstamo")** - `diagrama-secuencia.png` / `diagrama-secuencia.puml`
4. **Visor interactivo (SVG)** - `visor-uml-actualizado.html`

![Clases](diagrama-clases.png)
![Paquetes](diagrama-paquetes.png)
![Secuencia](diagrama-secuencia.png)

## Estructura de proyectos
```text
amortizacion-lib/  -> com.banco.amortizacion   (se exporta como amortizacion-lib.jar)
banco-app/         -> com.banco.app (+ controller, model, data)
SistemaBancario1/  -> Interfaz gráfica Swing (Inicio, Login, SecionIniciada, Deposito, Prestamos, Admin)
```

## Formato de los archivos CSV (separador `;`, con encabezado)
```text
usuarios.csv       id;rol;username;password;nombre            (rol = CLIENTE | GERENTE)
cuentas.csv        idCuenta;idCliente;saldo
transacciones.csv  idTransaccion;idCuenta;tipo;monto;fecha;descripcion
prestamos.csv      idPrestamo;idCliente;idCuenta;montoOriginal;tasaAnual;plazoMeses;cuotasPagadas;estado;fechaInicio
```

## Decisiones de diseño y supuestos
- **Gerente:** es un `Usuario` con su propio login (`Rol.GERENTE`) y pantalla `Admin`. Puede ver clientes y préstamos y registrar el pago de una cuota, que se debita de la cuenta del cliente (`PAGO_CUOTA`).
- **Tasa de interés:** constante `TASA_ANUAL` en `PrestamoController`. La librería la recibe por parámetro (no la conoce).
- **Persistencia:** carga al iniciar; guarda tras operaciones de depósito/retiro o préstamo y al cerrar sesión.
- **Singleton:** `BancoContext` guarda usuarios, cuentas (con sus transacciones) y préstamos.
- **MVC y Vista:** la lógica de negocio y persistencia reside en `banco-app` y la interfaz en `SistemaBancario1` (`Inicio` es la ventana de arranque).