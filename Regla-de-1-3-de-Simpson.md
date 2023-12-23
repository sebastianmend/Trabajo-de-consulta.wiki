
***
 **La Regla de 1/3 de Simpson**

La integración numérica desempeña un papel fundamental en la aproximación de áreas bajo curvas, lo que se usa en muchos campos, especialmente en ingenierías, uno de los métodos de integración numérica se denomina como Simpson 1/3.

El método Simpson se utiliza para aproximar el valor de una integral definida, nos ayuda a calcular integrales definidas donde se conectan grupos sucesivos de tres puntos sobre la curva mediante parábolas de segundo grado. A las fórmulas que resultan de calcular la integral bajo estos polinomios se les llama Reglas de Simpson. Se utiliza la fórmula:

**Fórmula general**

$$
\int_{a}^{b} f(x) dx ≅ (b − a) \frac{(a) + 4f(x̄) + f(b)}{6}
$$

En donde x̄ es el punto medio entre los limites a y b, se obtiene de la siguiente forma:

$$ 
x̄ = \frac{a + b}{2} 
$$

Un ejemplo de aproximación es el siguiente:

$$
\int_{3}^{5} (-x^2+8x-12) dx ≅ 7.33
$$

**Aplicar una solucion en Scala:**

Una vez comprendidos los conceptos básicos del método Simpson, crearemos una función en Scala con el nombre de ``` integracion ``` en donde aplicaremos dicho método para calcular el aproximado de cualquier función f(x).

Como vimos en el ejemplo, el resultado que nos arroja el método Simpson es un numero real, por lo tanto y para tener una mayor aproximación al resultado, debemos programar nuestra función para que regrese un valor de tipo Double (real)

**Parámetros de la función:**

Tomando en cuenta la función:

$$
\int_{a}^{b} f(x) dx ≅ (b − a) \frac{(a) + 4f(x̄) + f(b)}{6}
$$

Podemos ver que son 3 los parámetros que necesitamos para poder realizar cualquier integral:
(En esta explicación se usa el primer ejemplo: )

$$
\int_{3}^{5} (-x^2+8x-12) dx ≅ 7.33
$$


* Limites: Dos de estos tres parámetros son los limites del intervalo sobre el cual se calculará la integral, en este caso usaremos las variables a y b

```scala
val b = 5
val a = 3

```

* Función f(x): Definimos la función que deseamos integrar:

```scala

def f(x: Double): Double = -x * x + 8 * x - 12

```

* El siguiente elemento que necesitaremos es la media aritmética (x̄), de la que recordemos necesitamos saber los limites de nuestra integral para poder calcularla, por ello podremos programar el calculo de esta variable dentro de nuestra función integracion  y guardar el resultado en una variable llamado "h" 

```scala

  val h = (a + b) / 2

```

* Ahora vamos a programar la formula general de Simpson para que se realice la evaluación de la integral con los parámetros que estamos ingresando en esta la función 

```scala

  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
   result

```

* Ahora necesitamos codificar toda nuestra funcion ``` integracion ``` junto con lo anteriormente explicado

```scala

val b = 5
val a = 3
def f(x: Double): Double = -x * x + 8 * x - 12
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
integracion(a,b,f) //En esta parte llamamos a la funcion, enviando los argumentos necesarios

```

* Para Finalizar debemos Calcular el error que se presenta en cada aproximación, en este caso sería:

```scala

def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(7.33, integracion(a,b,f))
```


***
**Resolución de ejercicios:**

*  **Ejercicio 1:**

$$
\int_{3}^{5} (-x^2+8x-12) dx ≅ 7.33
$$

```scala

val b = 5 //Limites
val a = 3
def f(x: Double): Double = -x * x + 8 * x - 12 //Funcion a integrar
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2 //definimos h
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6 //calculamos de acuerdo a la fórmula
  result
}
integracion(a,b,f) //enviamos los parámetros necesarios nos devuelve 7.333333333333333

  def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
  margenError(7.33, integracion(a,b,f)) //calculamos el margen de error // devuelve 0.0033333333333329662

```

*  **Ejercicio 2:**

$$
\int_{0}^{2} 3x^2 dx ≅ 8
$$

```scala

val b = 2 //Limites
val a = 0
def f(x: Double): Double = 3* math.pow(x,2) //Funcion a integrar
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2 //definimos h
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6 //calculamos de acuerdo a la fórmula
  result
}
integracion(a,b,f) //enviamos los parámetros necesarios devuelve 8.0

def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(8, integracion(a,b,f)) //calculamos el margen de error y nos devuelve 0.0
```

*  **Ejercicio 3:**

$$
\int_{-1}^{1} (x+ 2x^2-x^3+5x^4) dx ≅ 3.33$$

```scala

val b = 1 //Limites
val a = -1
def f(x: Double): Double = x + (2 * Math.pow(x,2)) - (Math.pow(x,3)) + (5 * Math.pow(x,4)) //Funcion a integrar
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2 //definimos h
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6 //calculamos de acuerdo a la fórmula
  result
}
integracion(a,b,f) //enviamos los parámetros necesarios y nos devuelve 4.666666666666667

def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(3.333, integracion(a,b,f)) //calculamos el margen de error y nos devuelve 1.3336666666666668
```

*  **Ejercicio 4:**

$$
\int_{1}^{2} (2 * x + 1)/(x^2 + x) dx ≅ 1.09861$$

```scala

val b = 2 //Limites
val a = 1
def f(x: Double): Double = (2 * x + 1)/(Math.pow(x,2) + x) //Funcion a integrar
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2 //definimos h
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6 //calculamos de acuerdo a la fórmula
  result
}
integracion(a,b,f) //enviamos los parámetros necesarios y nos devuelve 1.0999999999999999

def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(1.09861, integracion(a,b,f)) //calculamos el margen de error y nos devuelve 0.0013899999999997803

```

*  **Ejercicio 5:**

$$
\int_{0}^{1} e^x dx ≅ 1.71828$$

```scala

val b = 1 //Limites
val a = 0
def f(x: Double): Double =  Math.pow(2.71828,x) //Funcion a integrar
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2 //definimos h
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6 //calculamos de acuerdo a la fórmula
  result
}
integracion(a,b,f) //enviamos los parámetros necesarios y nos devuelve 1.7188604774611995

def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(1.71828, integracion(a,b,f)) //calculamos el margen de error y nos devuelve 5.804774611994912E-4

```

*  **Ejercicio 6:**

$$
\int_{2}^{3} \frac{1}{\sqrt{x-1}} dx ≅ 0.828427$$

```scala

val b = 3 //Limites
val a = 2
def f(x: Double): Double =   1/sqrt(x-1) //Funcion a integrar
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2 //definimos h
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6 //calculamos de acuerdo a la fórmula
  result
}
integracion(a,b,f) //enviamos los parámetros necesarios y nos devuelve 0.8288488508162422

def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(0.828427, integracion(a,b,f)) //calculamos el margen de error y nos decuelve 4.2185081624213083E-4

```

*  **Ejercicio 7:**

$$
\int_{0}^{1} (1)/(1 + x^2) dx ≅ 0.785398$$

```scala

val b = 1 //Limites
val a = 0
def f(x: Double): Double =  1/(1 + Math.pow(x,2)) //Funcion a integrar
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2 //definimos h
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6 //calculamos de acuerdo a la fórmula
  result
}
integracion(a,b,f) //enviamos los parámetros necesarios y nos devuelve  0.7833333333333333

def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(0.785398, integracion(a,b,f)) //calculamos el margen de error y nos devuelve 0.0020646666666667146

```

 **Bibliografía:**
* https://ferestrepoca.github.io/paradigmas-de-programacion/reactive/reactive_teoria/index.html
* https://www.elladodelmal.com/2022/08/programacion-reactiva-frontend.html?m=1
* https://decidesoluciones.es/programacion-reactivo-funcional-con-akka-y-scala-y-su-aplicacion-a-la-optimizacion-combinatoria/
* https://www.manning.com/books/functional-programming-in-scala


















