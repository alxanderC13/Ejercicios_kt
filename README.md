# Fundamentos de Programación Orientada a Objetos en Kotlin

## Ejecución de los programas

Desde consola:

```bash
kotlin LibroApp.kt
kotlin InventarioApp.kt
kotlin VehiculosApp.kt
kotlin PagosApp.kt
kotlin BibliotecaApp.kt
```

También es posible ejecutarlos desde IntelliJ IDEA utilizando la función principal `main()` de cada archivo.

---

# Actividad 1: Gestión de Libros

Diseñar una clase denominada **Libro** que almacene la siguiente información:

* Nombre del libro
* Autor
* Año de publicación
* Cantidad de páginas

La clase deberá proporcionar funcionalidades para:

* Visualizar todos los datos del libro
* Determinar si pertenece a una publicación antigua o moderna

### Regla de validación

Se considerará una publicación antigua cuando su año de edición sea anterior al 2000.

### Entregables

* Archivo fuente desarrollado en Kotlin
* Evidencia de ejecución del programa
* Descripción de la solución implementada
* URL del repositorio Git utilizado para el proyecto

---

# Actividad 2: Control de Inventario

Implementar una clase llamada **ProductoInventario** para representar productos almacenados.

### Atributos

* Código del producto
* Nombre
* Precio (protegido mediante encapsulamiento)
* Existencias disponibles (protegidas mediante encapsulamiento)

### Funcionalidades requeridas

* Consultar precio
* Consultar stock
* Incrementar existencias
* Reducir existencias
* Actualizar precio

### Restricciones

* No se aceptan precios negativos
* No se puede reducir el stock por debajo de cero

### Entregables

* Código completo del ejercicio
* Capturas demostrando cambios en inventario y precio
* Explicación de la aplicación del encapsulamiento
* Enlace al repositorio Git

---

# Actividad 3: Jerarquía de Vehículos

Crear una clase principal denominada **Vehiculo**.

### Datos generales

* Marca
* Modelo
* Año de fabricación

### Método principal

* `mostrarDatos()`

A partir de ella desarrollar:

### Clase Auto

Atributo adicional:

* Cantidad de puertas

### Clase Motocicleta

Atributo adicional:

* Cilindraje

Cada clase derivada deberá redefinir el comportamiento del método `mostrarDatos()`.

### Entregables

* Implementación en Kotlin
* Evidencia de ejecución
* Explicación del concepto de herencia utilizado
* Repositorio actualizado

---

# Actividad 4: Sistema de Cobros

Definir una interfaz llamada **MetodoPago**.

### Operación requerida

```kotlin
procesarPago(monto: Double)
```

Implementar al menos tres alternativas de pago:

* Efectivo
* Tarjeta bancaria
* Transferencia electrónica

Cada método debe mostrar un comportamiento diferente durante el procesamiento del cobro.

Posteriormente recorrer una colección de métodos de pago y ejecutar la operación correspondiente.

### Entregables

* Código fuente
* Resultados obtenidos en ejecución
* Explicación del uso de polimorfismo
* Dirección del repositorio Git

---

# Actividad 5: Administración de Biblioteca

Desarrollar una aplicación sencilla para administrar préstamos de libros.

### Funciones mínimas

* Agregar libros al catálogo
* Consultar libros disponibles
* Registrar préstamos
* Registrar devoluciones
* Buscar ejemplares por nombre

### Información de cada libro

* Identificador único
* Título
* Autor
* Estado del préstamo

### Consideraciones técnicas

* Uso obligatorio de clases y objetos
* Aplicación de encapsulamiento
* Manejo de listas o colecciones
* Control para evitar préstamos duplicados
* Validación de devoluciones inválidas

### Entregables

* Implementación completa en Kotlin
* Capturas de funcionamiento
* Explicación general del sistema
* Repositorio Git actualizado

---

# Entrega Final

La entrega deberá incluir:

1. Código fuente de todas las actividades.
2. Evidencias de ejecución.
3. Explicaciones breves de cada solución.
4. Enlace al repositorio Git público donde se encuentren almacenados los ejercicios.
# Ejercicios_kt_POo
