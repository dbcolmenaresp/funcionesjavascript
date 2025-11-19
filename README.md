# funcionesjavascript
Fundamentos de las funciones en el lenguaje de programación Javascript

El Principio de Modularidad en la Programación Estructurada
El Principio de Modularidad es un concepto fundamental en la ingeniería de software y la programación. Se refiere a la práctica de diseñar un sistema o programa como un conjunto de módulos o componentes discretos e interdependientes.

En el contexto de la Programación Estructurada, la modularidad se logra principalmente mediante el uso de funciones o procedimientos que encapsulan tareas específicas.                                                         Modularidad en JavaScript (Programación Estructurada)
En JavaScript, el concepto de modularidad se manifiesta inicialmente en la Programación Estructurada a través de las funciones. Cada función que escribimos actúa como un módulo, encapsulando una lógica particular:

JavaScript

// Ejemplo de Módulo Funcional (Alta Cohesión)
function calcularIVA(precioBruto, tasa) {
    // Responsabilidad Única: Calcular un solo impuesto.
    return precioBruto * tasa;
}

// Ejemplo de Módulo Funcional (Bajo Acoplamiento)
function generarFactura(producto, tasaIVA) {
    // Se acopla mínimamente al módulo calcularIVA, solo a través de su interfaz (la llamada).
    const iva = calcularIVA(producto.precio, tasaIVA); 
    // ... más lógica de formato de factura ...
}                                                                                                                                                                         Independencia Funcional: La principal meta de la modularidad. Un módulo debe realizar una sola función (o un conjunto de funciones estrechamente relacionadas) y hacerlo de forma independiente a la lógica de otros módulos. Esta independencia se mide a través de dos métricas:

Cohesión: Mide la fuerza de las relaciones dentro de un módulo. Una alta cohesión es deseable, indicando que los elementos dentro del módulo están altamente relacionados entre sí y trabajan para lograr un único objetivo bien definido.

Para quienes puedan no tener claro el uso de las funciones en los programas, su función principal es la de evitar la repetición de código y aislar funciones o fragmentos de código de vital importancia y que deban ser optimizados.

## ⚙️ ¿Qué Son las Funciones en JavaScript?

Una función en **JavaScript** es un **bloque de código reutilizable** diseñado para realizar una tarea específica. Piensa en ella como una "máquina" a la que le das una entrada (parámetros), y ella procesa esa entrada para producir una salida (valor de retorno).

Son la columna vertebral de la programación estructurada y modular en JavaScript.

-----

## 💻 ¿Cómo Se Usan las Funciones?

El uso de funciones en JavaScript tiene dos pasos principales: **Definición** (creación) e **Invocación** (ejecución).

### 1\. Definición (Creación)

Hay varias formas de definir una función, siendo las más comunes la Declaración de Función y las Funciones Flecha:

#### A. Declaración de Función

Es la forma clásica y más sencilla de definir una función.

```javascript
function saludar(nombre) { // 'nombre' es el parámetro
    const mensaje = "Hola, " + nombre + "!";
    return mensaje; // Devuelve el valor
}
```

#### B. Función Flecha (Arrow Function)

Es una sintaxis más moderna, concisa y muy utilizada, especialmente para funciones anónimas o *callbacks*.

```javascript
const multiplicar = (a, b) => { // 'a' y 'b' son parámetros
    return a * b;
};

// Si solo tiene una expresión, puede ser aún más concisa:
const duplicar = x => x * 2;
```

### 2\. Invocación (Ejecución)

Para que el código dentro de la función se ejecute, debes **llamarla** por su nombre, pasando los **argumentos** (valores reales) necesarios.

```javascript
// Usando la función 'saludar'
const saludoPersona = saludar("Carlos");
console.log(saludoPersona); // Salida: Hola, Carlos!

// Usando la función 'multiplicar'
const resultado = multiplicar(5, 4);
console.log(resultado); // Salida: 20
```

-----

## 🔑 ¿Cuál es la Importancia de Su Uso?

El uso adecuado de funciones es esencial para escribir código de alta calidad. Su importancia se basa en tres principios de ingeniería de software:

### 1\. Reutilización de Código (Principio DRY)

DRY significa **"Don't Repeat Yourself"** (No te Repitas).

  * Si tienes una tarea que se realiza varias veces (ej. validar un formulario, calcular una tasa de interés), la **encapsulas en una función**.
  * Esto elimina la necesidad de escribir el mismo código una y otra vez, haciendo el código más ligero y eficiente.

### 2\. Modularidad y Organización

  * Permiten dividir un programa grande y complejo en **pequeñas unidades lógicas e independientes** (módulos).
  * Cada función se enfoca en una única responsabilidad (*Single Responsibility Principle*). Esto hace que el código sea **más fácil de leer, entender y mantener** (legibilidad).

### 3\. Abstracción

  * Las funciones permiten **ocultar la complejidad** del proceso.
  * Una vez que defines una función (`calcularImpuesto()`), otros desarrolladores (o tú mismo más tarde) solo necesitan saber qué entrada dar y qué salida esperar, sin tener que preocuparse por los detalles internos de cómo se realiza el cálculo.
  * Esto simplifica la construcción de sistemas complejos.

En resumen, las funciones son la herramienta principal para lograr **código limpio, mantenible y escalable** en cualquier proyecto de JavaScript.

Ejemplo claro y sencillo para comparar un programa sin funciones y el mismo programa refactorizado usando funciones. El programa calcula el promedio de tres calificaciones y determina si el estudiante aprueba o no.

---

*❌ Sin uso de funciones*

```javascript
// Programa sin funciones
let nota1 = 85;
let nota2 = 90;
let nota3 = 78;

let suma = nota1 + nota2 + nota3;
let promedio = suma / 3;

if (promedio>= 70) {
  console.log("El estudiante aprueba con promedio de " + promedio);
} else {
  console.log("El estudiante reprueba con promedio de " + promedio);
}
```

*Problemas:*
- Código repetitivo si necesitas hacer esto para varios estudiantes.
- Difícil de mantener y escalar.
- No hay reutilización.

---

*✅ Con uso de funciones*

```javascript
// Programa con funciones
function calcularPromedio(n1, n2, n3) {
  return (n1 + n2 + n3) / 3;
}

function verificarAprobacion(promedio) {
  if (promedio>= 70) {
    console.log("El estudiante aprueba con promedio de " + promedio);
} else {
    console.log("El estudiante reprueba con promedio de " + promedio);
}
}

// Uso de las funciones
let nota1 = 85;
let nota2 = 90;
let nota3 = 78;

let promedio = calcularPromedio(nota1, nota2, nota3);
verificarAprobacion(promedio);
```

*Ventajas:*
- Código más limpio y organizado.
- Fácil de reutilizar para múltiples estudiantes.
- Las funciones encapsulan la lógica, facilitando pruebas y mantenimiento.



Acoplamiento: Mide la fuerza de las interconexiones entre módulos diferentes. Un bajo acoplamiento es deseable, indicando que los módulos son débilmente dependientes entre sí. Un cambio en un módulo no debería requerir cambios extensos en otro módulo.
