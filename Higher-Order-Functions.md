
***
 **La Regla de 1/3 de Simpson**

Método de integración para calcular integrales definidas donde se conectan grupos sucesivos de tres puntos sobre la curva mediante parábolas de segundo grado. A las fórmulas que resultan de calcular la integral bajo estos polinomios se les llama Reglas de Simpson. Se utiliza la fórmula

:
En donde:
corresponde a:
Un ejemplo de aproximación es el siguiente:
Utilizando los conceptos expuestos anteriormente debe:
1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función . Se recomienda analizar lo
siguiente:
1. El tipo de dato que devolverá la función integracion
2. ¿Cuáles son los parámetros que recibe la función?
2. Aproxima el valor de las siguientes integrales definidas usando la función
integracion creada en el paso 1.

$$
\int_{a}^{b} f(x) dx ≅ (b − a) \frac{(a) + 4f(x̄) + f(b)}{6}
$$

En donde:

$$ 
x̄ = \frac{a + b}{2} 
$$