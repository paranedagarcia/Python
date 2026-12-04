---
id: composicion
title: "Composición"
sidebar_label: "📄 Composición"
hide_title: true
description: "Combinar u organizar múltiples objetos simples para construir un objeto más complejo"
---

## **Composición**

:::info[Código]
- [![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1EeggZPz0zB6fiapTPSSTo3fSlF4c5Gab?usp=sharing)

- [Juego de criaturas](https://colab.research.google.com/drive/1trVul9XNC3FuioAeXklXxDvcZJcoXr95?usp=sharing)
:::

:::info
[Presentación](https://patricioaraneda.cl/python/files/POO-composicion.pdf)
:::

![](img/poo-composicion-infografia.jpg)

La **composición** es un principio de diseño fundamental en la programación orientada a objetos que consiste en **combinar u organizar múltiples objetos simples para construir un objeto más complejo que actúa como el "todo"**. 

A diferencia de la herencia (que representa una relación de especialización *"Es-Un"*), la composición modela relaciones de componentes o partes de un todo, conocidas técnicamente como relaciones **"Tiene-Un" (*Has-A*)**.

![](img/Herencia_vs._Composicion.jpg)



Desde la perspectiva del programador, la composición se logra **declarando instancias de otras clases dentro de los atributos de una clase contenedora (o compuesto)**. En lugar de heredar los métodos de otra clase de forma invisible, el objeto compuesto proporciona una interfaz propia y la implementa **dirigiendo y delegando llamadas** a los objetos internos que tiene encapsulados.

Un ejemplo clásico del mundo real es un coche: un coche no *es un* motor, sino que un coche **tiene un** motor, una transmisión y faros. 

En código Python, la descomposición de una clase grande en partes más pequeñas que cooperan entre sí se vería así:

```python showLineNumbers
class Bateria:
    """Clase que representa un componente especializado."""
    def __init__(self, capacidad=40):
        self.capacidad = capacity

    def describir(self):
        return f"Batería de {self.capacidad} kWh"

class CocheElectrico:
    """Clase compuesta que encapsula el componente en sus atributos."""
    def __init__(self, marca, modelo):
        self.marca = marca
        self.modelo = modelo
        # COMPOSICIÓN: Creamos e introducemos el objeto Bateria dentro del coche
        self.bateria = Bateria(62) 

    def mostrar_especificaciones(self):
        # Delegamos la descripción en el objeto interno batería
        print(f"Vehículo: {self.marca} | {self.bateria.describir()}")
```


### Composición vs. Agregación

El diseño con clases a veces distingue entre dos formas de composición según el **ciclo de vida (*lifespan*)** de los objetos involucrados:

1.  **Composición Estricta:** Existe una dependencia de vida absoluta. El objeto contenedor (externo) controla por completo la creación y destrucción de los objetos internos. Si destruyes el compuesto, las partes se destruyen con él.
    *   *Ejemplo:* Un tablero de ajedrez y sus casillas. Si eliminas el tablero de la memoria, las casillas dejan de existir porque no tienen sentido fuera de él.
2.  **Agregación (o Composición Débil):** Los objetos relacionados se crean de forma independiente y pueden existir fuera del objeto contenedor, sobreviviendo a su destrucción.
    *   *Ejemplo:* Un cliente o un servidor en una tienda de pizzas. Los clientes van y vienen (se crean y se destruyen para cada orden), pero la tienda o el mesero siguen existiendo independientemente.

A pesar de esta distinción teórica en el modelado, en la práctica y al momento de escribir el código de implementación en Python, ambas relaciones se estructuran exactamente de la misma manera (guardando referencias a otros objetos en los atributos de una instancia).


### Composición frente a la herencia

Existe un famoso lema en la arquitectura de software: *"Favorece la composición sobre la herencia"*. Esto se debe a varias razones:

*   **Evita el acoplamiento fuerte:** La herencia acopla fuertemente a las subclases con sus padres; si cambias el constructor o un método de la clase base, puedes romper accidentalmente todo el árbol de herencia. En la composición, las clases componentes son independientes y autónomas, lo que facilita enormemente el mantenimiento y las pruebas aisladas.
*   **Flexibilidad en tiempo de ejecución:** La herencia es estática (se define al escribir el código). Con composición, puedes cambiar dinámicamente un componente interno por otro diferente en tiempo de ejecución siempre que cumpla con la misma interfaz.
*   **Simplifica taxonomías confusas:** Tratar de clasificar el mundo exclusivamente mediante herencia estricta puede llevar a contradicciones complejas (como decidir si una `Manzana` debe heredar de `Fruta` o de `Postre`). La composición resuelve esto de manera limpia al permitir que una clase simplemente "tenga" diferentes componentes según el contexto.


### Composición vs. Herencia

La diferencia fundamental entre **herencia** y **composición** radica en el tipo de relación lógica que modelan entre las clases y la forma técnica en que reutilizan y estructuran el código:


#### 1. La Distinción Semántica: "¿Es un?" frente a "¿Tiene un?"

* **Herencia (Relación *"Es-Un"* / *Is-A*):**
  * Modela una **especialización taxonómica** donde una clase hija o subclase es una variante más específica de una superclase o clase padre.
  * *Ejemplo del mundo real:* Un `CocheElectrico` **es un** `Automovil`; un `PerroRescate` **es un** `Perro`; un `Circulo` **es una** `Figura`.

* **Composición (Relación *"Tiene-Un"* / *Has-A*):**
  * Modela una **relación de ensamblado o de partes de un todo**, donde un objeto complejo contiene uno o varios objetos más simples como atributos.
  * *Ejemplo del mundo real:* Un `Automovil` **tiene un** `Motor` y **tiene una** `Bateria`; una `Casa` **tiene** `Habitaciones`; un `Pedido` **tiene** `Productos`.



#### 2. Comparativa Técnica y de Arquitectura

| Característica | Herencia (*Inheritance*) | Composición (*Composition*) |
| :--- | :--- | :--- |
| **Relación Lógica** | **"Es-Un"** (*Is-A*). | **"Tiene-Un"** (*Has-A*). |
| **Mecanismo de Reutilización** | **Por extensión**: La subclase absorbe automáticamente todos los atributos y métodos públicos/protegidos de la superclase. | **Por delegación**: El objeto contenedor invoca métodos de los objetos que contiene como atributos. |
| **Búsqueda de Atributos** | Hacia arriba en la jerarquía mediante el orden de resolución de métodos (**MRO / Algoritmo C3**). | Hacia abajo o directo: accede explícitamente a `self.componente.metodo()`. |
| **Nivel de Acoplamiento** | **Fuerte (*Tight coupling*)**: Cambiar la firma o lógica de la clase base puede romper las subclases derivadas. | **Débil (*Loose coupling*)**: Las partes son independientes y pueden modificarse o probarse de forma aislada. |
| **Momento de Configuración** | **Estático**: La jerarquía queda fija al definir la clase en el código. | **Dinámico**: Los componentes pueden cambiarse o reasignarse en tiempo de ejecución (`objeto.motor = NuevoMotor()`). |
| **Riesgo Común** | **Explosión de clases** y cadenas frágiles ante herencia múltiple profunda. | Mayor cantidad de código puente para delegar métodos manualmente. |



#### 3. Ejemplo Práctico Comparado en Python

#### Enfoque con Herencia ("Es-Un")
En la herencia, la subclase hereda directamente los atributos y métodos de la superclase y llama a su constructor mediante `super()`:

```python
class Vehiculo:
    def __init__(self, marca: str, modelo: str):
        self.marca = marca
        self.modelo = modelo

    def encender(self):
        return f"{self.marca} {self.modelo} está en marcha."

# CocheElectrico ES UN Vehiculo
class CocheElectrico(Vehiculo):
    def __init__(self, marca: str, modelo: str, capacidad_bateria: int):
        super().__init__(marca, modelo)  # Reutiliza el inicializador base
        self.capacidad_bateria = capacidad_bateria
```

#### Enfoque con Composición ("Tiene-Un")
En la composición, separamos la batería en su propia clase autónoma y la inyectamos como un atributo del vehículo, delegando la tarea en ella:

```python
class Bateria:
    def __init__(self, capacidad_kwh: int = 60):
        self.capacidad_kwh = capacidad_kwh

    def obtener_autonomia(self) -> int:
        return self.capacidad_kwh * 6  # Estimación en km

class CocheElectrico:
    def __init__(self, marca: str, modelo: str, capacidad_bateria: int):
        self.marca = marca
        self.modelo = modelo
        # COMPOSICIÓN: El coche TIENE UNA batería
        self.bateria = Bateria(capacidad_bateria)

    def calcular_rango(self) -> str:
        # DELEGACIÓN: Pasa la llamada al objeto interno
        km = self.bateria.obtener_autonomia()
        return f"{self.marca} {self.modelo} tiene una autonomía estimada de {km} km."
```



#### 4. Regla de Oro: *"Favorece la composición sobre la herencia"*

Existe una directiva clásica en diseño de software (*Gang of Four*) que aconseja **preferir la composición frente a la herencia**:

1. **Usa Herencia cuando:**
   * La relación "Es-Un" sea incuestionable y permanente.
   * Se cumpla de manera estricta el **Principio de Sustitución de Liskov (LSP)**: cualquier parte del programa que espere la superclase debe poder funcionar exactamente igual con la subclase sin fallar.
   * Desees construir plantillas con métodos abstractos obligatorios mediante el módulo `abc`.

2. **Usa Composición cuando:**
   * Quieras evitar problemas de herencia múltiple compleja o jerarquías rígidas que crecen exponencialmente (como intentar modelar guerreros, magos, voladores y nadadores con subclases combinadas).
   * Los componentes o comportamientos deban ser intercambiables durante la ejecución del programa.
   * Simplemente necesites agrupar piezas o partes dentro de un contenedor (como items dentro de un pedido o botones dentro de una ventana gráfica).



## **Ejercicios de práctica**

La idea central que se practica en todos es:

> **Composición:** una clase contiene objetos de otra clase y los utiliza para cumplir su responsabilidad.
> Se puede pensar como una relación **“tiene un” (has-a)**.

Por ejemplo:

```text
Computador
 ├── Procesador
 └── Memoria
```

Donde un `Computador` **tiene un** `Procesador` y **tiene una** `Memoria`.


#### Progresión 

Los cinco ejercicios de práctica pueden utilizarse como una secuencia de aprendizaje:

| Ejercicio     | Composición                         | Concepto principal              |
| ------------- | ----------------------------------- | ------------------------------- |
| 1. Casa       | `Casa → Habitacion`                 | Lista de objetos                |
| 2. Automóvil  | `Automovil → Motor`                 | Objeto contenido                |
| 3. Computador | `Computador → Procesador + Memoria` | Varios componentes              |
| 4. Biblioteca | `Biblioteca → Libro*`               | Colección de objetos            |
| 5. Pedido     | `Pedido → Producto*`                | Composición + lógica de negocio |

La progresión sería:

```text
Objeto
   ↓
Objeto que contiene otro objeto
   ↓
Objeto que contiene varios objetos
   ↓
Objeto que contiene una colección
   ↓
Objeto que utiliza sus componentes para realizar operaciones
```

#### Una distinción conceptual importante

Conviene introducir desde el principio la siguiente pregunta:

> **¿Qué relación existe entre las clases?**

Por ejemplo:

```text
Automóvil ───── tiene un ───── Motor
Computador ──── tiene un ───── Procesador
Biblioteca ──── tiene muchos ─ Libro
Pedido ──────── tiene muchos ─ Producto
```

Esto ayuda a diferenciar **composición** de **herencia**.

<br />
<Tabs>
<TabItem value="ej1" label="Ejercicio" default>
<div class="alert alert--primary">

#### Una casa tiene habitaciones (Nivel: ⭐ Básico)

Comprender la idea más simple de composición: una clase `Casa` contiene objetos de la clase `Habitacion`.

**Enunciado**

Crea un programa que modele una casa.

Cada habitación debe tener:

* un nombre, por ejemplo `"Dormitorio"`
* una superficie en metros cuadrados.

La clase `Casa` debe:

* tener una dirección;
* contener varias habitaciones;
* permitir agregar habitaciones;
* mostrar las habitaciones de la casa;
* calcular la superficie total.

El programa debe crear una casa y agregar tres habitaciones.
</div>
</TabItem>
<TabItem value="ej1-python" label="🖥️ Código" >

```python showLineNumbers
class Habitacion:
    def __init__(self, nombre, superficie):
        self.nombre = nombre
        self.superficie = superficie

    def mostrar(self):
        print(f"{self.nombre}: {self.superficie} m²")


class Casa:
    def __init__(self, direccion):
        self.direccion = direccion
        self.habitaciones = []

    def agregar_habitacion(self, habitacion):
        self.habitaciones.append(habitacion)

    def mostrar_habitaciones(self):
        print(f"Casa ubicada en: {self.direccion}")

        for habitacion in self.habitaciones:
            habitacion.mostrar()

    def superficie_total(self):
        total = 0

        for habitacion in self.habitaciones:
            total += habitacion.superficie

        return total


# Crear habitaciones
dormitorio = Habitacion("Dormitorio", 15)
cocina = Habitacion("Cocina", 12)
living = Habitacion("Living", 25)

# Crear casa
casa = Casa("Av. Los Pinos 123")

# Agregar habitaciones
casa.agregar_habitacion(dormitorio)
casa.agregar_habitacion(cocina)
casa.agregar_habitacion(living)

# Mostrar información
casa.mostrar_habitaciones()

print(f"Superficie total: {casa.superficie_total()} m²")
```
```text
Casa ubicada en: Av. Los Pinos 123
Dormitorio: 15 m²
Cocina: 12 m²
Living: 25 m²
Superficie total: 52 m²
```
</TabItem>
<TabItem value="ej1-text" label="📄 Detalle" >

#### ¿Dónde está la composición?

En esta línea:

```python
self.habitaciones = []
```

La clase `Casa` mantiene una colección de objetos `Habitacion`.

Posteriormente:

```python
casa.agregar_habitacion(dormitorio)
```

hace que un objeto `Casa` contenga un objeto `Habitacion`.

#### Concepto que se debe aprender

```text
Casa
 ├── Habitacion
 ├── Habitacion
 └── Habitacion
```

La clase `Casa` **usa y contiene objetos de otra clase**.
</TabItem>
</Tabs>


<br />
<Tabs>
<TabItem value="ej2" label="Ejercicio" default>
<div class="alert alert--primary">

#### Ejemplo 2: Un automóvil tiene un motor (Nivel: ⭐⭐ Básico)

Introducir una composición más directa: un objeto es creado **dentro de otro objeto**.

**Enunciado**

Crea un programa para representar un automóvil.

El automóvil debe tener:

* marca;
* modelo;
* un motor.

El motor debe tener:

* tipo de combustible;
* potencia.

La clase `Automovil` debe tener métodos para:

* mostrar sus características;
* arrancar el motor.

El motor debe tener un método `arrancar()`.
</div>
</TabItem>
<TabItem value="ej2-python" label="🖥️ Código" >

```python showLineNumbers
class Motor:
    def __init__(self, combustible, potencia):
        self.combustible = combustible
        self.potencia = potencia

    def arrancar(self):
        print("El motor está funcionando.")


class Automovil:
    def __init__(self, marca, modelo):
        self.marca = marca
        self.modelo = modelo

        # Composición
        self.motor = Motor("Gasolina", 120)

    def mostrar(self):
        print(f"Marca: {self.marca}")
        print(f"Modelo: {self.modelo}")
        print(f"Combustible: {self.motor.combustible}")
        print(f"Potencia: {self.motor.potencia} HP")

    def arrancar(self):
        print(f"El automóvil {self.marca} {self.modelo} está arrancando.")
        self.motor.arrancar()


# Crear automóvil
auto = Automovil("Toyota", "Yaris")

# Mostrar información
auto.mostrar()

print()

# Arrancar automóvil
auto.arrancar()
```
```text
Resultado:
Marca: Toyota
Modelo: Yaris
Combustible: Gasolina
Potencia: 120 HP

El automóvil Toyota Yaris está arrancando.
El motor está funcionando.
```
</TabItem>
<TabItem value="ej2-text" label="📄 Detalle" >

#### ¿Qué ocurre?

Cuando hacemos:

```python
auto = Automovil("Toyota", "Yaris")
```

el constructor de `Automovil` ejecuta:

```python
self.motor = Motor("Gasolina", 120)
```

Por lo tanto, el automóvil crea y contiene su propio motor.

La estructura conceptual es:

```text
Automovil
   │
   └── Motor
```

#### Una característica importante

El usuario del programa **no necesita crear directamente el motor**:

```python
auto = Automovil("Toyota", "Yaris")
```

El automóvil se encarga de construirlo.

Esto permite mostrar una forma muy intuitiva de composición:

> Un automóvil **está compuesto por** un motor.
</TabItem>
</Tabs>



<br />
<Tabs>
<TabItem value="ej3" label="Ejercicio" default>
<div class="alert alert--primary">

#### Ejemplo 3: Un computador tiene procesador y memoria (Nivel: ⭐⭐ Básico-intermedio)

Aprender que una clase puede estar compuesta por **varios objetos de diferentes clases**.

**Enunciado**

Desarrolla un programa que represente un computador.

Debe existir una clase `Procesador` con:

* marca;
* modelo.

Debe existir una clase `Memoria` con:

* capacidad en GB.

La clase `Computador` debe tener:

* marca;
* procesador;
* memoria.

Debe permitir:

* mostrar las características;
* encender el computador.
</div>
</TabItem>
<TabItem value="ej3-python" label="🖥️ Código" >

```python showLineNumbers
class Procesador:
    def __init__(self, marca, modelo):
        self.marca = marca
        self.modelo = modelo

    def mostrar(self):
        print(f"Procesador: {self.marca} {self.modelo}")


class Memoria:
    def __init__(self, capacidad):
        self.capacidad = capacidad

    def mostrar(self):
        print(f"Memoria RAM: {self.capacidad} GB")


class Computador:
    def __init__(self, marca, procesador, memoria):
        self.marca = marca
        self.procesador = procesador
        self.memoria = memoria

    def mostrar(self):
        print(f"Computador: {self.marca}")
        self.procesador.mostrar()
        self.memoria.mostrar()

    def encender(self):
        print("El computador se está encendiendo...")
        print("Sistema iniciado.")


# Crear componentes
procesador = Procesador("Intel", "Core i5")
memoria = Memoria(16)

# Crear computador
computador = Computador(
    "Dell",
    procesador,
    memoria
)

# Mostrar información
computador.mostrar()

print()

# Encender
computador.encender()
```
```text
Computador: Dell
Procesador: Intel Core i5
Memoria RAM: 16 GB

El computador se está encendiendo...
Sistema iniciado.
```
</TabItem>
<TabItem value="ej3-text" label="📄 Detalle" >

#### ¿La composición?

Aquí:

```python
class Computador:
    def __init__(self, marca, procesador, memoria):
        self.marca = marca
        self.procesador = procesador
        self.memoria = memoria
```

El objeto `Computador` contiene:

```text
Computador
 ├── Procesador
 └── Memoria
```

Una característica interesante es que los componentes se crean antes:

```python
procesador = Procesador("Intel", "Core i5")
memoria = Memoria(16)
```

y luego se entregan al computador:

```python
computador = Computador(
    "Dell",
    procesador,
    memoria
)
```

Esto permite introducir una idea importante:

> La composición no significa necesariamente que el objeto componente deba ser creado dentro del constructor de la clase principal.

</TabItem>
</Tabs>


<br />
<Tabs>
<TabItem value="ej4" label="Ejercicio" default>
<div class="alert alert--primary">

#### Ejemplo 4: Una biblioteca contiene libros (Nivel: ⭐⭐⭐ Intermedio)

Practicar composición utilizando **listas de objetos** y métodos que trabajan sobre esos objetos.

**Enunciado**

Desarrolla un sistema simple para administrar una biblioteca.

Cada `Libro` debe tener:

* título;
* autor;
* año de publicación.

La clase `Biblioteca` debe:

* tener un nombre;
* contener una lista de libros;
* permitir agregar libros;
* mostrar todos los libros;
* buscar libros por autor.

El programa debe crear una biblioteca y agregar al menos cuatro libros.
</div>
</TabItem>
<TabItem value="ej4-python" label="🖥️ Código" >

```python showLineNumbers
class Libro:
    def __init__(self, titulo, autor, anio):
        self.titulo = titulo
        self.autor = autor
        self.anio = anio

    def mostrar(self):
        print(
            f"{self.titulo} - "
            f"{self.autor} - "
            f"{self.anio}"
        )


class Biblioteca:
    def __init__(self, nombre):
        self.nombre = nombre
        self.libros = []

    def agregar_libro(self, libro):
        self.libros.append(libro)

    def mostrar_libros(self):
        print(f"Biblioteca: {self.nombre}")
        print("Libros disponibles:")

        for libro in self.libros:
            libro.mostrar()

    def buscar_por_autor(self, autor):
        print(f"\nLibros de {autor}:")

        for libro in self.libros:
            if libro.autor == autor:
                libro.mostrar()


# Crear libros
libro1 = Libro(
    "Cien años de soledad",
    "Gabriel García Márquez",
    1967
)

libro2 = Libro(
    "El amor en los tiempos del cólera",
    "Gabriel García Márquez",
    1985
)

libro3 = Libro(
    "1984",
    "George Orwell",
    1949
)

libro4 = Libro(
    "Rebelión en la granja",
    "George Orwell",
    1945
)

# Crear biblioteca
biblioteca = Biblioteca("Biblioteca Central")

# Agregar libros
biblioteca.agregar_libro(libro1)
biblioteca.agregar_libro(libro2)
biblioteca.agregar_libro(libro3)
biblioteca.agregar_libro(libro4)

# Mostrar libros
biblioteca.mostrar_libros()

# Buscar por autor
biblioteca.buscar_por_autor("George Orwell")
```
```text
Biblioteca: Biblioteca Central
Libros disponibles:
Cien años de soledad - Gabriel García Márquez - 1967
El amor en los tiempos del cólera - Gabriel García Márquez - 1985
1984 - George Orwell - 1949
Rebelión en la granja - George Orwell - 1945

Libros de George Orwell:
1984 - George Orwell - 1949
Rebelión en la granja - George Orwell - 1945
```
</TabItem>
<TabItem value="ej4-text" label="📄 Detalle" >

#### ¿Qué se aprende?

La clase:

```python
Biblioteca
```

contiene una colección:

```python
self.libros = []
```

y esa colección contiene objetos:

```python
Libro
```

Visualmente:

```text
Biblioteca
    │
    ├── Libro
    ├── Libro
    ├── Libro
    └── Libro
```

Esto es especialmente importante porque permite pasar desde una composición simple:

```text
Automovil → Motor
```

a una composición:

```text
Biblioteca → muchos Libros
```
</TabItem>
</Tabs>


<br />
<Tabs>
<TabItem value="ej5" label="Ejercicio" default>
<div class="alert alert--primary">

#### Ejemplo 5: Un pedido tiene productos (Nivel: ⭐⭐⭐ Intermedio)

Integrar composición, listas, métodos y cálculo de información.

Este ejercicio puede ser muy útil para que los alumnos comprendan una aplicación cercana a sistemas informáticos reales.

**Enunciado**

Desarrolla un pequeño sistema para representar un pedido de una tienda.

Debe existir una clase `Producto` con:

* nombre;
* precio.

Debe existir una clase `Pedido` con:

* número de pedido;
* cliente;
* lista de productos.

El pedido debe permitir:

1. agregar productos;
2. mostrar los productos;
3. calcular el total;
4. mostrar un resumen del pedido.
</div>
</TabItem>
<TabItem value="ej5-python" label="🖥️ Código" >

```python showLineNumbers
class Producto:
    def __init__(self, nombre, precio):
        self.nombre = nombre
        self.precio = precio

    def mostrar(self):
        print(f"{self.nombre}: ${self.precio}")


class Pedido:
    def __init__(self, numero, cliente):
        self.numero = numero
        self.cliente = cliente
        self.productos = []

    def agregar_producto(self, producto):
        self.productos.append(producto)

    def calcular_total(self):
        total = 0

        for producto in self.productos:
            total += producto.precio

        return total

    def mostrar(self):
        print("===== PEDIDO =====")
        print(f"Número: {self.numero}")
        print(f"Cliente: {self.cliente}")
        print("\nProductos:")

        for producto in self.productos:
            producto.mostrar()

        print("------------------")
        print(f"Total: ${self.calcular_total()}")


# Crear productos
producto1 = Producto("Teclado", 25000)
producto2 = Producto("Mouse", 15000)
producto3 = Producto("Audífonos", 30000)

# Crear pedido
pedido = Pedido(1001, "Juan Pérez")

# Agregar productos
pedido.agregar_producto(producto1)
pedido.agregar_producto(producto2)
pedido.agregar_producto(producto3)

# Mostrar pedido
pedido.mostrar()
```
</TabItem>
<TabItem value="ej5-text" label="📄 Detalle" >

#### Resultado esperado

Conceptualmente:

```text
===== PEDIDO =====
Número: 1001
Cliente: Juan Pérez

Productos:
Teclado: $25000
Mouse: $15000
Audífonos: $30000
------------------
Total: $70000
```

#### ¿Dónde está la composición?

El objeto:

```python
pedido
```

contiene:

```python
self.productos
```

que es una lista de objetos `Producto`.

Por lo tanto:

```text
Pedido
 ├── Producto
 ├── Producto
 └── Producto
```

El método:

```python
def calcular_total(self):
```

también demuestra una ventaja importante de la POO: el `Pedido` sabe cómo trabajar con los objetos `Producto` que contiene.

</TabItem>
</Tabs>



---

## **Ejercicio práctico: Videojuego**

La **explosión de clases por abuso de herencia** (herencia profunda), y cómo resolverlo de manera elegante mediante **composición**.


### El Escenario: Un Sistema de Personajes de Videojuego

Imagina que estamos diseñando un juego de rol (RPG). 
*   Tenemos personajes básicos (`Personaje`).
*   Queremos personajes que puedan pelear con espada (`Guerrero`).
*   Queremos que algunos puedan volar (`GuerreroVolador`).

#### ❌ El Anti-patrón: La Rigidez de la Herencia Profunda

Si abordamos esto usando únicamente herencia, el árbol de clases rápidamente se vuelve inmanejable:

```python showLineNumbers
class Personaje:
    def __init__(self, nombre):
        self.nombre = nombre

class Guerrero(Personaje):
    def atacar(self):
        return f"{self.nombre} ataca ferozmente con su espada."

class GuerreroVolador(Guerrero):
    def desplazar(self):
        return f"{self.nombre} vuela majestuosamente por los cielos."
```

#### El gran problema de este diseño:
¿Qué ocurre si ahora queremos un **Mago** que también pueda volar (`MagoVolador`)? 
*   No podemos heredar de `GuerreroVolador` porque los magos no atacan con espada.
*   Si heredamos de `Personaje`, nos vemos obligados a **duplicar el código** del método `desplazar()` (vuelo) dentro de la clase `MagoVolador`.
*   Esto nos lleva a una explosión de clases redundantes (`MagoVolador`, `GuerreroVolador`, `MagoNadador`, `GuerreroNadador`, etc.). El código se vuelve rígido y sumamente difícil de mantener.


###  La Solución: Refactorización usando Composición

En lugar de definir lo que un personaje **es** mediante herencia rígida, definiremos lo que un personaje **tiene** (sus comportamientos) usando **composición**. 

Separamos los comportamientos cambiantes (ataque y movimiento) en sus propias clases independientes y se las inyectamos al personaje.

#### 1. Definimos los componentes de Comportamiento:

```python showLineNumbers
# --- Comportamientos de Movimiento ---
class Caminar:
    def mover(self, nombre):
        return f"{nombre} avanza caminando por el suelo."

class Volar:
    def mover(self, nombre):
        return f"{nombre} vuela majestuosamente por los cielos."


# --- Comportamientos de Ataque ---
class AtaqueEspada:
    def atacar(self, nombre):
        return f"{nombre} lanza un tajo feroz con su espada."

class AtaqueHechizo:
    def atacar(self, nombre):
        return f"{nombre} lanza una poderosa bola de fuego."
```

#### 2. Creamos la clase compuesta (`Personaje`):
Ahora, el personaje no tiene métodos de combate o movimiento fijos. En su lugar, **tiene** referencias a sus comportamientos y delega las tareas en ellos.

```python showLineNumbers
class Personaje:
    def __init__(self, nombre, motor_movimiento, motor_ataque):
        self.nombre = nombre
        # COMPOSICIÓN: El personaje tiene un comportamiento de movimiento y ataque
        self.movimiento = motor_movimiento
        self.ataque = motor_ataque

    def desplazar(self):
        # Delegamos la responsabilidad al objeto componente
        return self.movimiento.mover(self.nombre)

    def combatir(self):
        # Delegamos la responsabilidad al objeto componente
        return self.ataque.atacar(self.nombre)
```


### 3. La recompensa: Flexibilidad absoluta y cambios dinámicos

Al usar composición, crear combinaciones de personajes es asombrosamente sencillo y **no requiere crear nuevas clases**. Además, podemos alterar el comportamiento de un personaje en tiempo de ejecución.

```python showLineNumbers
# Creamos un Guerrero Volador combinando componentes
arthur = Personaje("Arthur", Volar(), AtaqueEspada())
print(arthur.desplazar())  # Salida: Arthur vuela majestuosamente por los cielos.
print(arthur.combatir())   # Salida: Arthur lanza un tajo feroz con su espada.

# Creamos un Mago Terrestre combinando componentes
gandalf = Personaje("Gandalf", Caminar(), AtaqueHechizo())
print(gandalf.desplazar())  # Salida: Gandalf avanza caminando por el suelo.
print(gandalf.combatir())   # Salida: Gandalf lanza una poderosa bola de fuego.

# --- ¡CAMBIO DINÁMICO EN TIEMPO DE EJECUCIÓN! ---
# Imagina que Gandalf aprende un hechizo para volar a mitad de la partida:
gandalf.movimiento = Volar()

print(gandalf.desplazar())  # Salida: Gandalf vuela majestuosamente por los cielos.
```

### ¿Por qué este diseño es superior?
1.  **Cero duplicación de código:** El código para "volar" o "atacar con espada" se escribe exactamente una sola vez.

2.  **Bajo acoplamiento:** Si en el futuro necesitas modificar cómo funciona el vuelo (`Volar`), solo editas esa clase. No corres el riesgo de romper la lógica de ataque de tus personajes.

3.  **Flexibilidad dinámica:** Puedes cambiar el equipamiento o las habilidades de un personaje simplemente reasignando sus atributos (`personaje.ataque = AtaqueArco()`), algo imposible de lograr si usaras herencia estricta.


### ¿Por qué elegir Composición frente a Herencia en Videojuegos?

En el diseño de criaturas RPG, utilizar la herencia rígida genera graves problemas de mantenibilidad:
* ❌ **Explosión de clases:** Intentar crear `class Pikachu(PokemonElectrico, PokemonAtacante, Evolucionable)` requiere crear subclases para cada combinación posible de tipos y habilidades.
* ❌ **Acoplamiento fuerte:** Cambios en la clase base `Pokemon` afectan impredeciblemente a todas las subclases.

Con **Composición**, definimos componentes independientes y modulares:
* Una **Criatura** *tiene un* **TipoElemento** (`Fuego`, `Agua`, `Electricidad`).
* Una **Criatura** *tiene un* conjunto de **Estadísticas** (HP, Ataque, Defensa, Velocidad).
* Una **Criatura** *tiene un* repertorio de **Movimientos**.
* Un **Entrenador** *tiene un* **Equipo** y *tiene una* **Mochila**.


#### 1. Componentes Base: Tipos Elementales y Estadísticas
```python
from enum import Enum, auto
from typing import List, Optional

class Elemento(Enum):
    NORMAL = auto()
    FUEGO = auto()
    AGUA = auto()
    PLANTA = auto()
    ELECTRICIDAD = auto()

class TipoElemento:
    """Componente que define la identidad elemental y multiplicadores de daño."""
    EFECTIVIDADES = {
        (Elemento.AGUA, Elemento.FUEGO): 2.0,
        (Elemento.FUEGO, Elemento.PLANTA): 2.0,
        (Elemento.PLANTA, Elemento.AGUA): 2.0,
        (Elemento.ELECTRICIDAD, Elemento.AGUA): 2.0,
        (Elemento.FUEGO, Elemento.AGUA): 0.5,
        (Elemento.AGUA, Elemento.PLANTA): 0.5,
        (Elemento.PLANTA, Elemento.FUEGO): 0.5,
    }

    def __init__(self, elemento_principal: Elemento):
        self.elemento = elemento_principal

    def calcular_multiplicador(self, elemento_objetivo: Elemento) -> float:
        return self.EFECTIVIDADES.get((self.elemento, elemento_objetivo), 1.0)

    def __repr__(self) -> str:
        return f"Tipo({self.elemento.name})"

class Estadisticas:
    """Componente para gestionar salud, defensa y velocidad."""
    def __init__(self, hp_max: int, ataque: int, defensa: int, velocidad: int):
        self.hp_max = hp_max
        self.hp_actual = hp_max
        self.ataque = ataque
        self.defensa = defensa
        self.velocidad = velocidad

    def recibir_dano(self, cantidad: int) -> int:
        dano_efectivo = max(1, cantidad - (self.defensa // 4))
        self.hp_actual = max(0, self.hp_actual - dano_efectivo)
        return dano_efectivo

    def curar(self, cantidad: int):
        self.hp_actual = min(self.hp_max, self.hp_actual + cantidad)

    @property
    def esta_debilitado(self) -> bool:
        return self.hp_actual <= 0

    def __repr__(self) -> str:
        return f"HP: {self.hp_actual}/{self.hp_max} | ATK: {self.ataque} | DEF: {self.defensa}"
```


#### 2. Componentes de Ataque, Ítems y Mochila
```python
class Movimiento:
    """Componente individual de ataque."""
    def __init__(self, nombre: str, tipo: Elemento, potencia: int, pp_max: int):
        self.nombre = nombre
        self.tipo = tipo
        self.potencia = potencia
        self.pp_max = pp_max
        self.pp_actual = pp_max

    def usar(self) -> bool:
        if self.pp_actual > 0:
            self.pp_actual -= 1
            return True
        return False

class ItemCurativo:
    """Objeto que cura a una criatura."""
    def __init__(self, nombre: str, puntos_curacion: int):
        self.nombre = nombre
        self.puntos_curacion = puntos_curacion

    def usar_en(self, objetivo_stats: Estadisticas) -> str:
        if objetivo_stats.esta_debilitado:
            return f"❌ {self.nombre} no se puede usar en una criatura debilitada."
        hp_antes = objetivo_stats.hp_actual
        objetivo_stats.curar(self.puntos_curacion)
        return f"💊 ¡Se usó {self.nombre}! Restauró {objetivo_stats.hp_actual - hp_antes} HP."

class Mochila:
    """Componente inventario compuesto por una lista de ítems."""
    def __init__(self):
        self.items: List[ItemCurativo] = []

    def agregar_item(self, item: ItemCurativo):
        self.items.append(item)

    def usar_item(self, indice: int, objetivo_stats: Estadisticas) -> str:
        if 0 <= indice < len(self.items):
            return self.items.pop(indice).usar_en(objetivo_stats)
        return "❌ Ítem no encontrado."
```


#### 3. La Entidad `Criatura` Ensamblada por Composición
```python
class Criatura:
    """Entidad principal armada mediante composición de componentes."""
    def __init__(self, nombre: str, tipo_elemento: TipoElemento, stats: Estadisticas):
        self.nombre = nombre
        self.tipo = tipo_elemento                # COMPONENTE 1: Tipo Elemental
        self.stats = stats                       # COMPONENTE 2: Estadísticas
        self.movimientos: List[Movimiento] = []  # COMPONENTE 3: Colección de Movimientos

    def aprender_movimiento(self, movimiento: Movimiento) -> str:
        if len(self.movimientos) >= 4:
            return f"❌ {self.nombre} ya conoce 4 movimientos."
        self.movimientos.append(movimiento)
        return f"✨ {self.nombre} aprendió '{movimiento.nombre}'!"

    def atacar(self, indice_movimiento: int, objetivo: 'Criatura') -> str:
        if self.stats.esta_debilitado:
            return f"❌ {self.nombre} está debilitado."

        mov = self.movimientos[indice_movimiento]
        if not mov.usar():
            return f"❌ ¡{mov.nombre} no tiene suficientes PP!"

        mult = TipoElemento(mov.tipo).calcular_multiplicador(objetivo.tipo.elemento)
        dano_base = int((self.stats.ataque * (mov.potencia / 50)) * mult)
        dano_real = objetivo.stats.recibir_dano(dano_base)

        efectividad = " 🔥 ¡Súper efectivo!" if mult > 1.0 else (" 🛡️ Poco efectivo..." if mult < 1.0 else "")
        return f"⚔️ {self.nombre} usó '{mov.nombre}' contra {objetivo.nombre}. Causó {dano_real} de daño.{efectividad}"
```


#### 4. Entrenador y Equipo de Batalla
```python
class EquipoCriaturas:
    """Componente que administra un grupo de hasta 6 criaturas."""
    def __init__(self):
        self.criaturas: List[Criatura] = []
        self.indice_activa: int = 0

    def capturar(self, criatura: Criatura):
        if len(self.criaturas) < 6:
            self.criaturas.append(criatura)

    @property
    def activa(self) -> Optional[Criatura]:
        return self.criaturas[self.indice_activa] if self.criaturas else None

    def cambiar_activa(self, nuevo_indice: int) -> str:
        if 0 <= nuevo_indice < len(self.criaturas):
            if not self.criaturas[nuevo_indice].stats.esta_debilitado:
                self.indice_activa = nuevo_indice
                return f"🔄 ¡Adelante, {self.activa.nombre}!"
        return "❌ Cambio no permitido."

class Entrenador:
    """Clase compuesta por Nombre, Equipo y Mochila."""
    def __init__(self, nombre: str):
        self.nombre = nombre
        self.equipo = EquipoCriaturas()  # COMPONENTE: Equipo
        self.mochila = Mochila()          # COMPONENTE: Mochila
```


#### Simulación de la Batalla en Ejecución

```python
# Creación de ataques y criaturas
lanzallamas = Movimiento("Lanzallamas", Elemento.FUEGO, potencia=90, pp_max=15)
hidrobomba = Movimiento("Hidrobomba", Elemento.AGUA, potencia=110, pp_max=5)
impactrueno = Movimiento("Impactrueno", Elemento.ELECTRICIDAD, potencia=65, pp_max=20)

flamadrag = Criatura("Flamadrag", TipoElemento(Elemento.FUEGO), Estadisticas(100, 85, 50, 90))
flamadrag.aprender_movimiento(lanzallamas)

acuabestia = Criatura("Acuabestia", TipoElemento(Elemento.AGUA), Estadisticas(120, 70, 70, 60))
acuabestia.aprender_movimiento(hidrobomba)

chispazap = Criatura("Chispazap", TipoElemento(Elemento.ELECTRICIDAD), Estadisticas(80, 95, 40, 110))
chispazap.aprender_movimiento(impactrueno)

# Entrenadores
ash = Entrenador("Ash")
ash.equipo.capturar(flamadrag)
ash.equipo.capturar(chispazap)

misty = Entrenador("Misty")
misty.equipo.capturar(acuabestia)

# Batalla de ejemplo
print(ash.equipo.activa.atacar(0, misty.equipo.activa))
# Output: ⚔️ Flamadrag usó 'Lanzallamas' contra Acuabestia. Causó 59 de daño. 🛡️ Poco efectivo...

print(misty.equipo.activa.atacar(0, ash.equipo.activa))
# Output: ⚔️ Acuabestia usó 'Hidrobomba' contra Flamadrag. Causó 296 de daño. 🔥 ¡Súper efectivo!
```
---
## **Ejercicios básicos**

<br />
<Tabs>
<TabItem value="abs1" label="Ejercicio" default>
<div class="alert alert--primary">
**Auto y Motor**

Crea una clase `Motor` que tenga el atributo `tipo` (por ejemplo: "Gasolina", "Eléctrico") y un método `encender()` que devuelva el texto `"Motor encendido"`. Luego, crea una clase `Auto` que tenga una `marca` y contenga una instancia de `Motor`. El auto debe tener un método `arrancar()` que use el método del motor para mostrar el mensaje.
</div>
</TabItem>
<TabItem value="abs1-python" label="🖥️ Código" >

```python showLineNumbers
class Motor:
    def __init__(self, tipo):
        self.tipo = tipo

    def encender(self):
        return f"El motor {self.tipo} está en marcha."

class Auto:
    def __init__(self, marca, tipo_motor):
        self.marca = marca
        # Composición: el auto 'tiene un' motor
        self.motor = Motor(tipo_motor)

    def arrancar(self):
        print(f"Arrancando {self.marca}: {self.motor.encender()}")

# Uso
mi_auto = Auto("Toyota", "Híbrido")
mi_auto.arrancar()
```
</TabItem>
</Tabs>

<br />
<Tabs>
<TabItem value="abs1" label="Ejercicio" default>
<div class="alert alert--primary">
**Persona y Dirección**

Crea una clase `Direccion` con los atributos `calle`, `numero` y `ciudad`, y un método `obtener_direccion_completa()`. Luego, crea una clase `Persona` con `nombre` y un atributo `direccion` que reciba un objeto `Direccion`. La persona debe tener un método `mostrar_perfil()` que imprima su nombre junto a su dirección.
</div>
</TabItem>
<TabItem value="abs1-python" label="🖥️ Código" >

```python showLineNumbers
class Direccion:
    def __init__(self, calle, numero, ciudad):
        self.calle = calle
        self.numero = numero
        self.ciudad = ciudad

    def obtener_direccion_completa(self):
        return f"{self.calle} #{self.numero}, {self.ciudad}"

class Persona:
    def __init__(self, nombre, direccion):
        self.nombre = nombre
        # Composición pasando el objeto ya creado
        self.direccion = direccion

    def mostrar_perfil(self):
        print(f"Nombre: {self.nombre}")
        print(f"Dirección: {self.direccion.obtener_direccion_completa()}")

# Uso
dir_alumno = Direccion("Av. Siempreviva", 742, "Springfield")
alumno = Persona("Homero Simpson", dir_alumno)
alumno.mostrar_perfil()
```
</TabItem>
</Tabs>

<br />
<Tabs>
<TabItem value="abs1" label="Ejercicio" default>
<div class="alert alert--primary">
**Teléfono y Batería**

Crea una clase `Bateria` con un atributo `capacidad_mah` (miliamperios) y un método `estado()`. Crea una clase `Telefono` con `modelo` y que cree internamente su propia `Bateria`. El teléfono debe tener un método `info_telefono()` que muestre el modelo y la capacidad de su batería.
</div>
</TabItem>
<TabItem value="abs1-python" label="🖥️ Código" >

```python showLineNumbers
class Bateria:
    def __init__(self, capacidad_mah):
        self.capacidad_mah = capacidad_mah

    def estado(self):
        return f"{self.capacidad_mah} mAh"

class Telefono:
    def __init__(self, modelo, capacidad_bateria):
        self.modelo = modelo
        # Composición: la batería forma parte integral del teléfono
        self.bateria = Bateria(capacidad_bateria)

    def info_telefono(self):
        print(f"Teléfono: {self.modelo} | Capacidad de batería: {self.bateria.estado()}")

# Uso
celular = Telefono("Pixel 8", 4575)
celular.info_telefono()
```
</TabItem>
</Tabs>


<br />
<Tabs>
<TabItem value="abs1" label="Ejercicio" default>
<div class="alert alert--primary">
Computadora y Procesador

**Enunciado:**

Crea una clase `Procesador` con atributos `marca_cpu` y `frecuencia_ghz`. Agrega un método `procesar()` que imprima que está trabajando a esa frecuencia. Luego, crea una clase `Computadora` que reciba un `Procesador` en su constructor y tenga un método `ejecutar_tarea(nombre_tarea)` que invoque al procesador.
</div>
</TabItem>
<TabItem value="abs1-python" label="🖥️ Código" >

```python showLineNumbers
class Procesador:
    def __init__(self, marca_cpu, frecuencia_ghz):
        self.marca_cpu = marca_cpu
        self.frecuencia_ghz = frecuencia_ghz

    def procesar(self):
        return f"Procesando a {self.frecuencia_ghz} GHz en CPU {self.marca_cpu}..."

class Computadora:
    def __init__(self, marca, procesador):
        self.marca = marca
        self.procesador = procesador

    def ejecutar_tarea(self, tarea):
        print(f"Iniciando tarea '{tarea}' en PC {self.marca}:")
        print(self.procesador.procesar())

# Uso
cpu = Procesador("Intel Core i5", 3.2)
pc = Computadora("Dell", cpu)
pc.ejecutar_tarea("Renderizar video")
```
</TabItem>
</Tabs>


<br />
<Tabs>
<TabItem value="abs1" label="Ejercicio" default>
<div class="alert alert--primary">
Carrito de Compras y Productos (Composición 1 a Muchos)

**Enunciado:**

Crea una clase `Producto` con `nombre` y `precio`. Luego, crea una clase `CarritoCompras` que contenga una lista interna de productos. Debe tener métodos para `agregar_producto(producto)` y `calcular_total()` que sume el precio de todos los productos que contiene el carrito.
</div>
</TabItem>
<TabItem value="abs1-python" label="🖥️ Código" >

```python showLineNumbers
class Producto:
    def __init__(self, nombre, precio):
        self.nombre = nombre
        self.precio = precio

class CarritoCompras:
    def __init__(self):
        # Composición 1 a N: el carrito almacena una colección de objetos Producto
        self.productos = []

    def agregar_producto(self, producto):
        self.productos.append(producto)
        print(f"Añadido: {producto.nombre} (${producto.precio})")

    def calcular_total(self):
        total = sum(p.precio for p in self.productos)
        return total

# Uso
p1 = Producto("Cuaderno", 2.50)
p2 = Producto("Bolígrafo", 1.20)
p3 = Producto("Mochila", 15.00)

carrito = CarritoCompras()
carrito.agregar_producto(p1)
carrito.agregar_producto(p2)
carrito.agregar_producto(p3)

print(f"Total a pagar: ${carrito.calcular_total():.2f}")
```
</TabItem>
</Tabs>


---
## **Ejercicios intermedios**

<br />
<Tabs>
<TabItem value="abs1" label="Ejercicio" default>
<div class="alert alert--primary">
**Sistema de Comercio Electrónico (Gestión de Pedidos)**

**📐 Arquitectura**

Un `Pedido` **tiene un** `Cliente`, **tiene una** `DireccionEnvio`, **tiene un** `MetodoPago` y **tiene una lista de** `ItemPedido`. Ninguno de estos componentes requiere heredar entre sí; se ensamblan para formar la transacción.
</div>
</TabItem>
<TabItem value="abs1-python" label="🖥️ Código" >


```python showLineNumbers
# Componente 1: Cliente
class Cliente:
    def __init__(self, nombre: str, email: str):
        self.nombre = nombre
        self.email = email

# Componente 2: Dirección de Envío
class DireccionEnvio:
    def __init__(self, calle: str, ciudad: str, codigo_postal: str):
        self.calle = calle
        self.ciudad = ciudad
        self.codigo_postal = codigo_postal

    def obtener_formato(self) -> str:
        return f"{self.calle}, {self.ciudad} (CP: {self.codigo_postal})"

# Componente 3: Ítem de Pedido
class ItemPedido:
    def __init__(self, producto: str, precio_unitario: float, cantidad: int):
        self.producto = producto
        self.precio_unitario = precio_unitario
        self.cantidad = cantidad

    def calcular_subtotal(self) -> float:
        return self.precio_unitario * self.cantidad

# Componente 4: Método de Pago
class MetodoPago:
    def __init__(self, tipo: str, ultimos_digitos: str):
        self.tipo = tipo
        self.ultimos_digitos = ultimos_digitos

    def procesar_pago(self, monto: float) -> str:
        return f"💳 Pago de ${monto:.2f} procesado mediante {self.tipo} (****{self.ultimos_digitos})."

# Clase Compuesta: Pedido
class Pedido:
    def __init__(self, cliente: Cliente, direccion: DireccionEnvio, metodo_pago: MetodoPago):
        self.cliente = cliente               # COMPOSICIÓN
        self.direccion = direccion           # COMPOSICIÓN
        self.metodo_pago = metodo_pago       # COMPOSICIÓN
        self.items: list[ItemPedido] = []    # COMPOSICIÓN (Colección)

    def agregar_item(self, item: ItemPedido):
        self.items.append(item)

    def calcular_total(self) -> float:
        return sum(item.calcular_subtotal() for item in self.items)

    def procesar_pedido(self) -> str:
        if not self.items:
            return "❌ El pedido no contiene artículos."

        total = self.calcular_total()
        pago_res = self.metodo_pago.procesar_pago(total)

        resumen = [
            "📦 --- RESUMEN DE COMPRA ---",
            f"Cliente: {self.cliente.nombre} ({self.cliente.email})",
            f"Envío: {self.direccion.obtener_formato()}",
            "Detalle de artículos:"
        ]
        for item in self.items:
            resumen.append(f"  • {item.producto} x{item.cantidad}: ${item.calcular_subtotal():.2f}")

        resumen.append(f"Total a pagar: ${total:.2f}")
        resumen.append(pago_res)
        return "\n".join(resumen)

# --- PRUEBA DEL SISTEMA 1 ---
cliente = Cliente("Carlos Gómez", "carlos@email.com")
direccion = DireccionEnvio("Av. Providencia 1234", "Santiago", "7500000")
pago = MetodoPago("Tarjeta de Crédito", "4321")

pedido = Pedido(cliente, direccion, pago)
pedido.agregar_item(ItemPedido("Teclado Mecánico", 75.0, 1))
pedido.agregar_item(ItemPedido("Mouse Inalámbrico", 25.0, 2))

print(pedido.procesar_pedido())
```
</TabItem>
</Tabs>

<br />
<Tabs>
<TabItem value="abs1" label="Ejercicio" default>
<div class="alert alert--primary">
**Sistema de Casa Inteligente (Smart Home)**

**📐 Arquitectura**

Una `CasaInteligente` **tiene una lista de** `Habitacion`. Cada `Habitacion` **tiene una colección de** `Sensor` y `Actuador`. La casa automatiza su entorno evaluando los valores de los componentes de cada habitación.
</div>
</TabItem>
<TabItem value="abs1-python" label="🖥️ Código" >

```python showLineNumbers
# Componente 1: Sensor
class Sensor:
    def __init__(self, nombre: str, tipo: str, valor: float, unidad: str):
        self.nombre = nombre
        self.tipo = tipo
        self.valor = valor
        self.unidad = unidad

    def __repr__(self) -> str:
        return f"🌡️ {self.nombre}: {self.valor} {self.unidad}"

# Componente 2: Actuador
class Actuador:
    def __init__(self, nombre: str, tipo: str):
        self.nombre = nombre
        self.tipo = tipo
        self.encendido = False

    def encender(self):
        self.encendido = True

    def __repr__(self) -> str:
        estado = "🟢 ENCENDIDO" if self.encendido else "🔴 APAGADO"
        return f"💡 {self.nombre}: {estado}"

# Componente Intermedio Compuesto: Habitación
class Habitacion:
    def __init__(self, nombre: str):
        self.nombre = nombre
        self.sensores: list[Sensor] = []      # COMPOSICIÓN
        self.actuadores: list[Actuador] = []  # COMPOSICIÓN

    def agregar_sensor(self, sensor: Sensor):
        self.sensores.append(sensor)

    def agregar_actuador(self, actuador: Actuador):
        self.actuadores.append(actuador)

# Clase Compuesta Principal: CasaInteligente
class CasaInteligente:
    def __init__(self, nombre_propietario: str):
        self.nombre_propietario = nombre_propietario
        self.habitaciones: list[Habitacion] = []  # COMPOSICIÓN

    def agregar_habitacion(self, habitacion: Habitacion):
        self.habitaciones.append(habitacion)

    def automatizar_clima(self, umbral_temp: float = 24.0) -> list[str]:
        acciones = []
        for hab in self.habitaciones:
            for s in hab.sensores:
                if s.tipo == "Temperatura" and s.valor > umbral_temp:
                    for a in hab.actuadores:
                        if a.tipo == "Aire Acondicionado" and not a.encendido:
                            a.encender()
                            acciones.append(f"⚡ [Auto] {hab.nombre}: Se encendió {a.nombre} por temperatura elevada ({s.valor}°C).")
        return acciones

# --- PRUEBA DEL SISTEMA 2 ---
casa = CasaInteligente("Familia Silva")

# Habitación 1
dormitorio = Habitacion("Dormitorio Principal")
dormitorio.agregar_sensor(Sensor("Sensor Clima", "Temperatura", 26.5, "°C"))
dormitorio.agregar_actuador(Actuador("Split Frío", "Aire Acondicionado"))

casa.agregar_habitacion(dormitorio)

# Proceso de automatización
eventos = casa.automatizar_clima(umbral_temp=24.0)
for e in eventos:
    print(e)
print(f"Estado del actuador: {dormitorio.actuadores}")
```
</TabItem>
</Tabs>

<br />
<Tabs>
<TabItem value="abs1" label="Ejercicio" default>
<div class="alert alert--primary">
**Generador de Documentos y Reportes**

**📐 Arquitectura**

La clase `Reporte` **está compuesta por** un `Encabezado`, un `CuerpoGrafico`, una `FirmaDigital` y un `ExportadorFormato`. Esto permite cambiar el formato o la firma sin alterar la estructura del informe.
</div>
</TabItem>
<TabItem value="abs1-python" label="🖥️ Código" >

```python showLineNumbers
# Componente 1: Encabezado
class Encabezado:
    def __init__(self, titulo: str, empresa: str, fecha: str):
        self.titulo = titulo
        self.empresa = empresa
        self.fecha = fecha

    def renderizar(self) -> str:
        return f"========================================\n🏢 {self.empresa.upper()}\n📊 {self.titulo}\n📅 Fecha: {self.fecha}\n========================================"

# Componente 2: Cuerpo del Reporte
class CuerpoGrafico:
    def __init__(self):
        self.secciones: list[tuple[str, str]] = []

    def agregar_seccion(self, titulo_seccion: str, contenido: str):
        self.secciones.append((titulo_seccion, contenido))

    def renderizar(self) -> str:
        bloques = []
        for tit, cont in self.secciones:
            bloques.append(f"\n📌 [{tit}]\n{cont}")
        return "\n".join(bloques)

# Componente 3: Firma Digital
class FirmaDigital:
    def __init__(self, autor: str, hash_firma: str):
        self.autor = autor
        self.hash_firma = hash_firma

    def renderizar(self) -> str:
        return f"\n----------------------------------------\n✍️ Firmado por: {self.autor}\n🔒 HASH: {self.hash_firma}"

# Componente 4: Exportador de Formato
class ExportadorTexto:
    def exportar(self, enc: str, cuerpo: str, firma: str) -> str:
        return f"{enc}\n{cuerpo}\n{firma}"

# Clase Compuesta: Reporte
class Reporte:
    def __init__(self, encabezado: Encabezado, firma: FirmaDigital, exportador: ExportadorTexto):
        self.encabezado = encabezado   # COMPOSICIÓN
        self.cuerpo = CuerpoGrafico()   # COMPOSICIÓN
        self.firma = firma             # COMPOSICIÓN
        self.exportador = exportador   # COMPOSICIÓN

    def generar_documento(self) -> str:
        # Delega el renderizado a cada uno de sus componentes internos
        enc_str = self.encabezado.renderizar()
        cuerpo_str = self.cuerpo.renderizar()
        firma_str = self.firma.renderizar()
        return self.exportador.exportar(enc_str, cuerpo_str, firma_str)

# --- PRUEBA DEL SISTEMA 3 ---
encabezado = Encabezado("Informe Q3", "TechCorp S.A.", "2026-10-06")
firma = FirmaDigital("Dra. Elena Torres", "a1b2c3d4e5f67890")
exportador = ExportadorTexto()

reporte = Reporte(encabezado, firma, exportador)
reporte.cuerpo.agregar_seccion("Rendimiento", "Las ventas subieron un 15% respecto al trimestre anterior.")
reporte.cuerpo.agregar_seccion("Conclusión", "Se recomienda mantener las inversiones en I+D.")

print(reporte.generar_documento())
```
</TabItem>
</Tabs>




---
## **Ejercicios en Salud**


Ejemplos de programación con un nivel de dificultad equivalente (estructuras condicionales, entrada/salida de datos y operaciones aritméticas/lógicas), basados en el sistema de gestión de atención médica con:
- gestion de pacientes
- gestión de médicos
- atenciones médicas
- diagnósticos

Donde: los medicos atienden pacientes y generan diagnósticos y tratamientos, los pacientes presentan síntomas de enfermedades y son tratados por médicos.


<br/>
<Tabs>
<TabItem value="ej1" label="Ejercicio 1" default>
<div class="alert alert--primary">

#### Gestión de Pacientes

**Punto abordado:** Gestión de pacientes.

**Enunciado del problema:**  
Diseñar un algoritmo que permita registrar a un paciente y determinar la prioridad de su atención en la sala de urgencias. El programa debe solicitar el nombre del paciente, su edad y su nivel de dolor en una escala de 1 a 10. Si el nivel de dolor es mayor o igual a 8 o la edad del paciente es mayor a 65 años, la categoría asignada será **"Atención Inmediata"**. Si el nivel de dolor está entre 5 y 7, la categoría será **"Atención Prioritaria"**. En cualquier otro caso, se asignará **"Atención General"**. Finalmente, se deben imprimir los datos del paciente con su categoría correspondiente.
</div>
</TabItem>
<TabItem value="ej1-ps" label="📄 Pseudocódigo">

```text showLineNumbers
Algoritmo GestionPacientes
    Definir nombrePaciente, categoria Como Cadena
    Definir edad, nivelDolor Como Entero

    Escribir "Ingrese el nombre del paciente:"
    Leer nombrePaciente
    Escribir "Ingrese la edad del paciente:"
    Leer edad
    Escribir "Ingrese el nivel de dolor (1 al 10):"
    Leer nivelDolor

    Si nivelDolor >= 8 O edad > 65 Entonces
        categoria <- "Atención Inmediata"
    Sino
        Si nivelDolor >= 5 Y nivelDolor <= 7 Entonces
            categoria <- "Atención Prioritaria"
        Sino
            categoria <- "Atención General"
        FinSi
    FinSi

    Escribir "=== FICHA DE REGISTRO DE PACIENTE ==="
    Escribir "Nombre: ", nombrePaciente
    Escribir "Edad: ", edad
    Escribir "Nivel de Dolor: ", nivelDolor
    Escribir "Categoría Asignada: ", categoria
FinAlgoritmo
```
</TabItem>
<TabItem value="ej1-py" label="🖥️ Python">
Representamos al paciente como una entidad con atributos (nombre, edad, nivel_dolor) y encapsulamos la lógica de triage dentro del método **determinar_categoria()**

```python
class Paciente:
    def __init__(self, nombre: str, edad: int, nivel_dolor: int):
        self.nombre = nombre
        self.edad = edad
        self.nivel_dolor = nivel_dolor

    def determinar_categoria(self) -> str:
        """Determina la prioridad del paciente según su edad y nivel de dolor."""
        if self.nivel_dolor >= 8 or self.edad > 65:
            return "Atención Inmediata"
        elif 5 <= self.nivel_dolor <= 7:
            return "Atención Prioritaria"
        else:
            return "Atención General"

    def mostrar_ficha(self):
        """Imprime la ficha médica del paciente."""
        categoria = self.determinar_categoria()
        print("=== FICHA DE REGISTRO DE PACIENTE ===")
        print(f"Nombre: {self.nombre}")
        print(f"Edad: {self.edad} años")
        print(f"Nivel de Dolor: {self.nivel_dolor}/10")
        print(f"Categoría Asignada: {categoria}\n")


# --- Ejemplo de uso ---
paciente1 = Paciente(nombre="Ana Gómez", edad=70, nivel_dolor=4)
paciente2 = Paciente(nombre="Carlos Ruiz", edad=30, nivel_dolor=6)

paciente1.mostrar_ficha()
paciente2.mostrar_ficha()
```
</TabItem>
</Tabs><br/>


<br/>
<Tabs>
<TabItem value="ej2" label="Ejercicio 2" default>
<div class="alert alert--primary">

#### Gestión de Médicos

**Punto abordado:** Gestión de médicos.

**Enunciado del problema:**  
Diseñar un algoritmo para la evaluación de disponibilidad y remuneración de un médico en el centro de salud. El programa debe recibir el nombre del médico, su especialidad ("General" o "Especialista") y la cantidad de horas trabajadas en la semana. Si las horas trabajadas son menores a 40, su estado será **"Disponible para Turno"**; de lo contrario, será **"Límite de Horas Alcanzado"**. Además, si es "Especialista" y está "Disponible para Turno", se le calculará un bono semanal del 15% sobre su pago base (el pago base se calcula a \$20 USD por hora). Se debe mostrar el resumen con la disponibilidad y el pago total del médico.
</div>
</TabItem>
<TabItem value="ej2-ps" label="📄 Pseudocódigo">

```text showLineNumbers
Algoritmo GestionMedicos
    Definir nombreMedico, especialidad, estadoDisponibilidad Como Cadena
    Definir horasTrabajadas Como Entero
    Definir pagoBase, bono, pagoTotal Como Real

    Escribir "Ingrese el nombre del médico:"
    Leer nombreMedico
    Escribir "Ingrese la especialidad (General / Especialista):"
    Leer especialidad
    Escribir "Ingrese las horas trabajadas en la semana:"
    Leer horasTrabajadas

    pagoBase <- horasTrabajadas * 20.0
    bono <- 0.0

    Si horasTrabajadas < 40 Entonces
        estadoDisponibilidad <- "Disponible para Turno"
    Sino
        estadoDisponibilidad <- "Límite de Horas Alcanzado"
    FinSi

    Si especialidad = "Especialista" Y estadoDisponibilidad = "Disponible para Turno" Entonces
        bono <- pagoBase * 0.15
    FinSi

    pagoTotal <- pagoBase + bono

    Escribir "=== ESTADO Y REMUNERACIÓN DEL MÉDICO ==="
    Escribir "Médico: ", nombreMedico
    Escribir "Especialidad: ", especialidad
    Escribir "Horas Trabajadas: ", horasTrabajadas
    Escribir "Estado: ", estadoDisponibilidad
    Escribir "Pago Total Semanal ($): ", pagoTotal
FinAlgoritmo
```
</TabItem>
<TabItem value="ej2-py" label="🖥️ Python">
Utilizamos atributos de clase para tarifas estándar (TARIFA_HORA = 20.0), un @property para evaluar el estado de disponibilidad y métodos para calcular la remuneración semanal con bonos.

```python showLineNumbers
class Medico:
    TARIFA_HORA = 20.0  # Pago base por hora en USD

    def __init__(self, nombre: str, especialidad: str, horas_trabajadas: int):
        self.nombre = nombre
        self.especialidad = especialidad
        self.horas_trabajadas = horas_trabajadas

    @property
    def estado_disponibilidad(self) -> str:
        """Evalúa si el médico sobrepasó el límite de horas permitidas."""
        if self.horas_trabajadas < 40:
            return "Disponible para Turno"
        return "Límite de Horas Alcanzado"

    def calcular_remuneracion(self) -> tuple[float, float, float]:
        """Calcula el pago base, el bono por especialidad y el total semanal."""
        pago_base = self.horas_trabajadas * self.TARIFA_HORA
        bono = 0.0

        # Aplica un 15% de bono si es especialista y está disponible para turnos
        if self.especialidad.lower() == "especialista" and self.estado_disponibilidad == "Disponible para Turno":
            bono = pago_base * 0.15

        pago_total = pago_base + bono
        return pago_base, bono, pago_total

    def mostrar_resumen(self):
        """Muestra el reporte consolidado de disponibilidad y remuneración."""
        pago_base, bono, pago_total = self.calcular_remuneracion()
        print("=== ESTADO Y REMUNERACIÓN DEL MÉDICO ===")
        print(f"Médico: {self.nombre}")
        print(f"Especialidad: {self.especialidad}")
        print(f"Horas Trabajadas: {self.horas_trabajadas} hrs")
        print(f"Estado: {self.estado_disponibilidad}")
        print(f"Bono Aplicado: ${bono:.2f} USD")
        print(f"Pago Total Semanal: ${pago_total:.2f} USD\n")


# --- Ejemplo de uso ---
medico1 = Medico(nombre="Dr. Roberto Silva", especialidad="Especialista", horas_trabajadas=35)
medico2 = Medico(nombre="Dra. Laura Martínez", especialidad="General", horas_trabajadas=42)

medico1.mostrar_resumen()
medico2.mostrar_resumen()
```
</TabItem>
</Tabs><br/>


<br/>
<Tabs>
<TabItem value="ej3" label="Ejercicio 3" default>
<div class="alert alert--primary">

#### Diagnósticos y Tratamientos

**Punto abordado:** Diagnósticos.

**Enunciado del problema:**  
Diseñar un algoritmo que genere de forma automática un diagnóstico preliminar y su correspondiente tratamiento según los síntomas del paciente. El sistema solicitará la temperatura corporal en °C, si el paciente presenta tos (Verdadero/Falso) y si presenta dificultad respiratoria (Verdadero/Falso). Si la temperatura es mayor a 38.0 °C y presenta dificultad respiratoria, el diagnóstico será **"Infección Respiratoria Severa"** y el tratamiento **"Evaluación de Urgencias y Nebulización"**. Si la temperatura es mayor a 38.0 °C con tos pero sin dificultad respiratoria, el diagnóstico será **"Cuadro Gripal Fuerte"** y el tratamiento **"Analgésicos y Reposo"**. En cualquier otro escenario, el diagnóstico será **"Observación Preventiva"** y el tratamiento **"Hidratación y Control Térmico"**.
</div>
</TabItem>
<TabItem value="ej3-ps" label="📄 Pseudocódigo">

```text showLineNumbers
Algoritmo GeneracionDiagnostico
    Definir temperatura Como Real
    Definir tieneTos, tieneDificultadRespiratoria Como Logico
    Definir diagnostico, tratamiento Como Cadena

    Escribir "Ingrese la temperatura corporal (°C):"
    Leer temperatura
    Escribir "¿Presenta tos? (Verdadero / Falso):"
    Leer tieneTos
    Escribir "¿Presenta dificultad respiratoria? (Verdadero / Falso):"
    Leer tieneDificultadRespiratoria

    Si temperatura > 38.0 Y tieneDificultadRespiratoria = Verdadero Entonces
        diagnostico <- "Infección Respiratoria Severa"
        tratamiento <- "Evaluación de Urgencias y Nebulización"
    Sino
        Si temperatura > 38.0 Y tieneTos = Verdadero Entonces
            diagnostico <- "Cuadro Gripal Fuerte"
            tratamiento <- "Analgésicos y Reposo"
        Sino
            diagnostico <- "Observación Preventiva"
            tratamiento <- "Hidratación y Control Térmico"
        FinSi
    FinSi

    Escribir "=== INFORME DE DIAGNÓSTICO Y TRATAMIENTO ==="
    Escribir "Diagnóstico Emitido: ", diagnostico
    Escribir "Tratamiento Sugerido: ", tratamiento
FinAlgoritmo
```
</TabItem>
<TabItem value="ej3-py" label="🖥️ Python">
Encapsulamos la sintomatología del paciente en la clase **EvaluacionMedica**, retornando una tupla con el diagnóstico formal y la prescripción recomendada.

```python showLineNumbers
class EvaluacionMedica:
    def __init__(self, temperatura: float, tiene_tos: bool, tiene_dificultad_respiratoria: bool):
        self.temperatura = temperatura
        self.tiene_tos = tiene_tos
        self.tiene_dificultad_respiratoria = tiene_dificultad_respiratoria

    def evaluar_diagnostico(self) -> tuple[str, str]:
        """Evalúa los síntomas y emite un diagnóstico y tratamiento."""
        if self.temperatura > 38.0 and self.tiene_dificultad_respiratoria:
            diagnostico = "Infección Respiratoria Severa"
            tratamiento = "Evaluación de Urgencias y Nebulización"
        elif self.temperatura > 38.0 and self.tiene_tos:
            diagnostico = "Cuadro Gripal Fuerte"
            tratamiento = "Analgésicos y Reposo"
        else:
            diagnostico = "Observación Preventiva"
            tratamiento = "Hidratación y Control Térmico"

        return diagnostico, tratamiento

    def emitir_informe(self):
        """Imprime el resultado final de la consulta médica."""
        diagnostico, tratamiento = self.evaluar_diagnostico()
        print("=== INFORME DE DIAGNÓSTICO Y TRATAMIENTO ===")
        print(f"Temperatura Corporal: {self.temperatura}°C")
        print(f"Síntomas: Tos={self.tiene_tos}, Dificultad Respiratoria={self.tiene_dificultad_respiratoria}")
        print(f"Diagnóstico Emitido: {diagnostico}")
        print(f"Tratamiento Sugerido: {tratamiento}\n")


# --- Ejemplo de uso ---
consulta1 = EvaluacionMedica(temperatura=39.2, tiene_tos=True, tiene_dificultad_respiratoria=True)
consulta2 = EvaluacionMedica(temperatura=37.5, tiene_tos=True, tiene_dificultad_respiratoria=False)

consulta1.emitir_informe()
consulta2.emitir_informe()
```
</TabItem>
</Tabs><br/>

<br/>
<Tabs>
<TabItem value="ej4" label="Ejercicio 4" default>
<div class="alert alert--primary">

#### Atenciones Médicas

**Punto abordado:** Atenciones médicas (Cálculo de costos y facturación de la atención).

**Enunciado del problema:**  
Diseñar un algoritmo que calcule el costo total de una atención médica en función del tipo de consulta (**"General"** o **"Especialidad"**) y el tipo de cobertura del paciente (**"Sin Seguro"**, **"Seguro Básico"**, **"Seguro Premium"**). La tarifa base de la atención es de \$40 CLP para consulta General y \$70 USD para Especialidad. Si el paciente tiene "Seguro Básico", se aplica un 30% de descuento sobre la tarifa base; si tiene "Seguro Premium", se aplica un 60% de descuento; si no tiene seguro, no se otorga descuento. Finalmente, si el subtotal tras el descuento supera los \$50 CLP, se recarga un costo de gestión administrativa de \$5 CLP. El sistema debe mostrar el desglose completo del costo de la atención.
</div>
</TabItem>
<TabItem value="ej4-ps" label="📄 Pseudocódigo">

```text showLineNumbers
Algoritmo GestionAtencionMedica
    Definir tipoConsulta, tipoCobertura Como Cadena
    Definir tarifaBase, descuento, subtotal, costoFinal, recargo Como Real

    Escribir "Ingrese el tipo de consulta (General / Especialidad):"
    Leer tipoConsulta
    Escribir "Ingrese el tipo de cobertura (Sin Seguro / Seguro Básico / Seguro Premium):"
    Leer tipoCobertura

    Si tipoConsulta = "Especialidad" Entonces
        tarifaBase <- 70.0
    Sino
        tarifaBase <- 40.0
    FinSi

    Si tipoCobertura = "Seguro Básico" Entonces
        descuento <- tarifaBase * 0.30
    Sino
        Si tipoCobertura = "Seguro Premium" Entonces
            descuento <- tarifaBase * 0.60
        Sino
            descuento <- 0.0
        FinSi
    FinSi

    subtotal <- tarifaBase - descuento

    Si subtotal > 50.0 Entonces
        recargo <- 5.0
    Sino
        recargo <- 0.0
    FinSi

    costoFinal <- subtotal + recargo

    Escribir "=== REGISTRO Y FACTURACIÓN DE ATENCIÓN MÉDICA ==="
    Escribir "Tipo de Consulta: ", tipoConsulta
    Escribir "Tipo de Cobertura: ", tipoCobertura
    Escribir "Tarifa Base ($): ", tarifaBase
    Escribir "Descuento Aplicado ($): ", descuento
    Escribir "Recargo Administrativo ($): ", recargo
    Escribir "Monto Total a Pagar ($): ", costoFinal
FinAlgoritmo
```
</TabItem>
<TabItem value="ej4-py" label="🖥️ Python">
Encapsula la lógica de tarifas, descuentos por seguro y recargos administrativos.

```python showLineNumbers
class AtencionMedica:
    def __init__(self, tipo_consulta: str, tipo_cobertura: str):
        self.tipo_consulta = tipo_consulta
        self.tipo_cobertura = tipo_cobertura

    def calcular_facturacion() -> tuple[float, float, float, float, float]:
        """Calcula tarifa base, descuento, subtotal, recargo administrativo y total."""
        # Tarifa base
        tarifa_base = 70.0 if self.tipo_consulta.lower() == "especialidad" else 40.0

        # Descuento según cobertura
        cobertura = self.tipo_cobertura.lower()
        if cobertura in ["seguro básico", "seguro basico"]:
            descuento = tarifa_base * 0.30
        elif cobertura == "seguro premium":
            descuento = tarifa_base * 0.60
        else:
            descuento = 0.0

        subtotal = tarifa_base - descuento
        recargo = 5.0 if subtotal > 50.0 else 0.0
        monto_total = subtotal + recargo

        return tarifa_base, descuento, subtotal, recargo, monto_total
```

</TabItem>
</Tabs><br/>

<br/>
<Tabs>
<TabItem value="ej5" label="Ejercicio 5" default>
<div class="alert alert--primary">

#### Tratamientos y Prescripción Médica

**Punto abordado:** Tratamientos (Cálculo de posología y duración del tratamiento prescripto por el médico).

**Enunciado del problema:**  
Diseñar un algoritmo que calcule la cantidad total de dosis de un medicamento prescripto a un paciente y determine la necesidad de control médico según la severidad evaluada por el profesional (**"Leve"**, **"Moderada"**, **"Grave"**). El programa solicitará el nombre del medicamento, la frecuencia de toma en horas (ejemplo: cada 6, 8 o 12 horas) y la severidad del cuadro. La duración del tratamiento será de 3 días para un cuadro "Leve", 7 días para "Moderada" y 14 días para "Grave". La cantidad de tomas diarias se calcula dividiendo 24 entre la frecuencia en horas. Finalmente, el algoritmo debe imprimir el total de dosis a consumir y marcar si requiere **"Control Médico Obligatorio"** (si el total de dosis es mayor o igual a 28 o si la severidad es "Grave").
</div>
</TabItem>
<TabItem value="ej5-ps" label="📄 Pseudocódigo">

```text showLineNumbers
Algoritmo GestionTratamientos
    Definir nombreMedicamento, severidad Como Cadena
    Definir frecuenciaHoras, diasTratamiento, tomasDiarias, totalDosis Como Entero
    Definir requiereSupervision Como Logico

    Escribir "Ingrese el nombre del medicamento prescripto:"
    Leer nombreMedicamento
    Escribir "Ingrese la frecuencia de toma en horas (ej. 6, 8, 12):"
    Leer frecuenciaHoras
    Escribir "Ingrese la severidad del cuadro (Leve / Moderada / Grave):"
    Leer severidad

    Si severidad = "Grave" Entonces
        diasTratamiento <- 14
    Sino
        Si severidad = "Moderada" Entonces
            diasTratamiento <- 7
        Sino
            diasTratamiento <- 3
        FinSi
    FinSi

    tomasDiarias <- 24 / frecuenciaHoras
    totalDosis <- tomasDiarias * diasTratamiento

    Si totalDosis >= 28 O severidad = "Grave" Entonces
        requiereSupervision <- Verdadero
    Sino
        requiereSupervision <- Falso
    FinSi

    Escribir "=== PLAN DE TRATAMIENTO MÉDICO ==="
    Escribir "Medicamento Prescripto: ", nombreMedicamento
    Escribir "Severidad Evaluada: ", severidad
    Escribir "Duración del Tratamiento: ", diasTratamiento, " días"
    Escribir "Tomas Diarias: ", tomasDiarias, " dosis al día (cada ", frecuenciaHoras, " horas)"
    Escribir "Total de Dosis en el Tratamiento: ", totalDosis
    Escribir "¿Requiere Control Médico Obligatorio?: ", requiereSupervision
FinAlgoritmo
```
</TabItem>
<TabItem value="ej5-py" label="🖥️ Python">

Calcula la duración, las tomas diarias y la necesidad de supervisión médica obligatoria según la severidad y la frecuencia.

```python showLineNumbers
class Tratamiento:
    def __init__(self, medicamento: str, frecuencia_horas: int, severidad: str):
        self.medicamento = medicamento
        self.frecuencia_horas = frecuencia_horas
        self.severidad = severidad

    def calcular_posologia() -> tuple[int, int, int, bool]:
        """Calcula días de tratamiento, dosis diarias, dosis totales y requerimiento de control."""
        sev = self.severidad.lower()
        if sev == "grave":
            dias = 14
        elif sev == "moderada":
            dias = 7
        else:
            dias = 3

        tomas_diarias = int(24 / self.frecuencia_horas)
        total_dosis = tomas_diarias * dias
        requiere_control = (total_dosis >= 28) or (sev == "grave")

        return dias, tomas_diarias, total_dosis, requiere_control
```
</TabItem>
</Tabs><br/>



#### Código Python Unificado con Composición

Integración unificada de los tres ejercicios anteriores mediante el principio de Composición ("Tiene-Un").

En esta solución, la clase ConsultaMedica actúa como la entidad contenedora que engloba y coordina a las tres componentes independientes: un Paciente, un Medico y su EvaluacionMedica.

<details>
<summary>🌌 Sistema Unificado Completo</summary>

A continuación, la clase **`ConsultaMedica`** ensambla los 5 componentes en una única estructura modular ("Tiene-Un"):

```python showLineNumbers
from datetime import datetime

# ==========================================
# 1. COMPONENTE: PACIENTE
# ==========================================
class Paciente:
    def __init__(self, nombre: str, edad: int, nivel_dolor: int):
        self.nombre = nombre
        self.edad = edad
        self.nivel_dolor = nivel_dolor

    def determinar_categoria() -> str:
        if self.nivel_dolor >= 8 or self.edad > 65:
            return "Atención Inmediata"
        elif 5 <= self.nivel_dolor <= 7:
            return "Atención Prioritaria"
        return "Atención General"

# ==========================================
# 2. COMPONENTE: MÉDICO
# ==========================================
class Medico:
    def __init__(self, nombre: str, especialidad: str, horas_trabajadas: int):
        self.nombre = nombre
        self.especialidad = especialidad
        self.horas_trabajadas = horas_trabajadas

    @property
    def estado_disponibilidad(self) -> str:
        return "Disponible para Turno" if self.horas_trabajadas < 40 else "Límite de Horas Alcanzado"

# ==========================================
# 3. COMPONENTE: EVALUACIÓN MÉDICA
# ==========================================
class EvaluacionMedica:
    def __init__(self, temperatura: float, tiene_tos: bool, tiene_dificultad_respiratoria: bool):
        self.temperatura = temperatura
        self.tiene_tos = tiene_tos
        self.tiene_dificultad_respiratoria = tiene_dificultad_respiratoria

    def evaluar_diagnostico() -> tuple[str, str]:
        if self.temperatura > 38.0 and self.tiene_dificultad_respiratoria:
            return "Infección Respiratoria Severa", "Evaluación de Urgencias y Nebulización"
        elif self.temperatura > 38.0 and self.tiene_tos:
            return "Cuadro Gripal Fuerte", "Analgésicos y Reposo"
        return "Observación Preventiva", "Hidratación y Control Térmico"

# ==========================================
# 4. COMPONENTE: ATENCIÓN Y FACTURACIÓN
# ==========================================
class AtencionMedica:
    def __init__(self, tipo_consulta: str, tipo_cobertura: str):
        self.tipo_consulta = tipo_consulta
        self.tipo_cobertura = tipo_cobertura

    def calcular_facturacion() -> tuple[float, float, float, float, float]:
        tarifa_base = 70.0 if self.tipo_consulta.lower() == "especialidad" else 40.0
        cobertura = self.tipo_cobertura.lower()
        if cobertura in ["seguro básico", "seguro basico"]:
            descuento = tarifa_base * 0.30
        elif cobertura == "seguro premium":
            descuento = tarifa_base * 0.60
        else:
            descuento = 0.0

        subtotal = tarifa_base - descuento
        recargo = 5.0 if subtotal > 50.0 else 0.0
        monto_total = subtotal + recargo
        return tarifa_base, descuento, subtotal, recargo, monto_total

# ==========================================
# 5. COMPONENTE: TRATAMIENTO
# ==========================================
class Tratamiento:
    def __init__(self, medicamento: str, frecuencia_horas: int, severidad: str):
        self.medicamento = medicamento
        self.frecuencia_horas = frecuencia_horas
        self.severidad = severidad

    def calcular_posologia() -> tuple[int, int, int, bool]:
        sev = self.severidad.lower()
        if sev == "grave":
            dias = 14
        elif sev == "moderada":
            dias = 7
        else:
            dias = 3

        tomas_diarias = int(24 / self.frecuencia_horas)
        total_dosis = tomas_diarias * dias
        requiere_control = (total_dosis >= 28) or (sev == "grave")
        return dias, tomas_diarias, total_dosis, requiere_control

# ==========================================
# CLASE COMPUESTA INTEGRADA: CONSULTA MÉDICA
# ==========================================
class ConsultaMedica:
    """
    Ensambla Paciente, Medico, EvaluacionMedica, AtencionMedica y Tratamiento
    mediante el patrón de Composición ('Tiene-Un').
    """

    def __init__(
        self,
        id_consulta: int,
        paciente: Paciente,
        medico: Medico,
        evaluacion: EvaluacionMedica,
        atencion: AtencionMedica,
        tratamiento: Tratamiento,
    ):
        self.id_consulta = id_consulta
        self.fecha_hora = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.paciente = paciente        # COMPOSICIÓN 1
        self.medico = medico            # COMPOSICIÓN 2
        self.evaluacion = evaluacion    # COMPOSICIÓN 3
        self.atencion = atencion        # COMPOSICIÓN 4
        self.tratamiento = tratamiento  # COMPOSICIÓN 5

    def generar_expediente_completo() -> str:
        """Delega cálculos a cada componente y genera la ficha clínica consolidada."""
        triage = self.paciente.determinar_categoria()
        diag, indicacion = self.evaluacion.evaluar_diagnostico()
        base, desc, sub, rec, total = self.atencion.calcular_facturacion()
        dias, tomas_dia, dosis_tot, control = self.tratamiento.calcular_posologia()

        expediente = [
            "==================================================",
            f"🏥 EXPEDIENTE CLÍNICO INTEGRADO N° {self.id_consulta}",
            f"Fecha y Hora: {self.fecha_hora}",
            "==================================================",
            "👤 PACIENTE:",
            f"  • Nombre: {self.paciente.nombre} ({self.paciente.edad} años)",
            f"  • Nivel de Dolor: {self.paciente.nivel_dolor}/10 ➔ Prioridad: {triage}",
            "--------------------------------------------------",
            "👨‍⚕️ MÉDICO TRATANTE:",
            f"  • {self.medico.nombre} ({self.medico.especialidad})",
            f"  • Estado Horario: {self.medico.estado_disponibilidad}",
            "--------------------------------------------------",
            "📋 DIAGNÓSTICO Y SÍNTOMAS:",
            f"  • Temperatura: {self.evaluacion.temperatura}°C",
            f"  • Diagnóstico Emitido: {diag}",
            f"  • Indicación Principal: {indicacion}",
            "--------------------------------------------------",
            "💊 PLAN DE TRATAMIENTO Y POSOLOGÍA:",
            f"  • Medicamento: {self.tratamiento.medicamento}",
            f"  • Severidad del Cuadro: {self.tratamiento.severidad}",
            f"  • Esquema: {tomas_dia} dosis/día (cada {self.tratamiento.frecuencia_horas}h) por {dias} días",
            f"  • Total Dosis: {dosis_tot} ➔ ¿Control Obligatorio?: {'SÍ' if control else 'NO'}",
            "--------------------------------------------------",
            "💳 FACTURACIÓN Y COBERTURA:",
            f"  • Tipo Consulta: {self.atencion.tipo_consulta} | Cobertura: {self.atencion.tipo_cobertura}",
            f"  • Tarifa Base: ${base:.2f} USD | Descuento: -${desc:.2f} USD",
            f"  • Recargo Admin: +${rec:.2f} USD",
            f"  • TOTAL MÁS IMPUESTOS: ${total:.2f} USD",
            "==================================================",
        ]
        return "\n".join(expediente)

# ==========================================
# DEMOSTRACIÓN DE EJECUCIÓN
# ==========================================
if __name__ == "__main__":
    # Instanciamos los 5 componentes
    paciente1 = Paciente("Marta Sánchez", 72, nivel_dolor=9)
    medico1 = Medico("Dr. Álvaro Torres", "Especialista", horas_trabajadas=28)
    evaluacion1 = EvaluacionMedica(temperatura=38.9, tiene_tos=True, tiene_dificultad_respiratoria=True)
    atencion1 = AtencionMedica(tipo_consulta="Especialidad", tipo_cobertura="Seguro Básico")
    tratamiento1 = Tratamiento(medicamento="Amoxicilina + Nebulizaciones", frecuencia_horas=8, severidad="Grave")

    # Ensamblamos la consulta compuesta
    consulta_completa = ConsultaMedica(
        id_consulta=5001,
        paciente=paciente1,
        medico=medico1,
        evaluacion=evaluacion1,
        atencion=atencion1,
        tratamiento=tratamiento1,
    )

    # Imprimimos el reporte consolidado
    print(consulta_completa.generar_expediente_completo())
```
</details>



#### Beneficios Técnicos de esta Arquitectura

1. **Desacoplamiento:** Si el día de mañana cambia la fórmula de cálculo del pago del `Medico` o las categorías de triage del `Paciente`, la clase `ConsultaMedica` no necesita modificarse.

2. **Reutilización:** `Paciente`, `Medico` y `EvaluacionMedica` pueden usarse en otros procesos del hospital (como asignación de camas, liquidación de sueldos o historiales de urgencia) sin acoplarse a una consulta física.

3. **Delegación:** La clase `ConsultaMedica` no resuelve directamente los diagnósticos ni los honorarios, sino que le pide a cada objeto componente que ejecute su propia responsabilidad.


---
## 📝 **Test:** Composición

Antes de continuar, comprueba tus conocimientos.


import QuizComponent from '@site/src/components/Quiz';
import quiz from '@site/src/components/Quiz/data/poo-composicion.json';


<QuizComponent quiz={quiz} showInstantFeedback />